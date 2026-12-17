# Mosaico Test Datasets

A collection of scripts that download publicly available ROS bag datasets and
inject them into a running [Mosaico](https://mosaico.dev) instance. The
primary use-case is validating that the Mosaico platform correctly ingests a
variety of real-world sensor recordings (LiDAR, cameras, GPS, IMU, …) from
different ROS distributions and robot platforms.

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [Installation](#installation)
  - [Running Mosaico Server](#running-mosaico-server)
- [Datasets](#datasets)
  - [Connection](#connection)
  - [Dataset Configuration](#dataset-configuration)
- [Commands](#commands)
  - [1. Loading Datasets](#1-loading-datasets)
  - [2. Reconstructing Datasets](#2-reconstructing-datasets)
  - [3. Pruning Datasets](#3-pruning-datasets)
  - [4. Checking Streaming Start](#4-checking-streaming-start)
  - [5. Timing Statistics (upload + reconstruction)](#5-timing-statistics-upload--reconstruction)
- [Adding a New Dataset](#adding-a-new-dataset)

---

## Prerequisites

| Requirement | Version |
|---|---|
| Python | ≥ 3.11 |
| [uv](https://docs.astral.sh/uv/getting-started/installation/) | ≥ 0.13 |
| Docker + Docker Compose | any recent version |

---

## Installation

Install all Python dependencies with uv. The `mosaicolabs` package is installed
in editable mode from the local Mosaico checkout (see the note below).

```bash
# 1. Clone the repository
git clone <repo-url>
cd mosaico-test-datasets

# 2. Install dependencies (uv creates a .venv inside the project)
uv sync
```

> Note: Mosaico main repo should be available right next to `mosaico-test-datasets`

### Running Mosaico Server

All the next `commands` expect a live Mosaico server to be reachable. Create the Mosaico Server as you prefer and verify its presence with:

```bash
# Verify the daemon is listening on specified ip:port (in this case localhost:6726)
curl http://localhost:6726
```
---
## Datasets

Every folder under [src/Datasets/ros/](src/Datasets/ros/) that contains a
`dataset.toml` is a dataset. There is no global configuration file: each
`dataset.toml` describes one dataset, and anything it leaves out falls back to
the defaults in the table below.

### Connection

The commands do not read the server address from the datasets. They connect
with your default Mosaico profile (see `mosaico profile ls`) or the
`MOSAICO_*` environment variables, the same way the `mosaico` CLI does.

### Dataset Configuration

| Key | Description | Default |
|---|---|---|
| `bags` | Directory containing the rosbags (searched recursively) | required |
| `ros_distro` | `rosbags` store name, e.g. `"ROS2_JAZZY"`, `"ROS1_NOETIC"` | required |
| `topics` | Topic patterns to include; prefix a pattern with `!` to exclude it | all topics |
| `output` | Directory where [reconstructed](#2-reconstructing-datasets) rosbags are written | `reconstructed/` next to the `bags` directory |
| `storage_plugin` | Rosbag2 format for reconstructed bags: `"MCAP"` or `"SQLITE3"` (ignored for ROS1) | `"MCAP"` |
| `start_ns` | Only reconstruct messages at or after this timestamp (nanoseconds) | from the start |
| `end_ns` | Only reconstruct messages at or before this timestamp (nanoseconds) | until the end |

Relative paths resolve against the dataset folder; absolute paths are used
as they are. A misspelled key or an unknown value is reported with the file
name before any work is sent to the server.

To disable a dataset without deleting it, rename its `dataset.toml`
(for example to `dataset.disabled.toml`, as for NiuLinx).

> **Note** — Before ingesting a dataset make sure the rosbag files are present
> on disk at the dataset's `bags` path. Each dataset folder that ships
> a download script can be used to fetch the bags automatically, e.g.:
>
> ```bash
> bash src/Datasets/ros/UZH_FPV/download_uzh_fpv.sh
> bash src/Datasets/ros/SugarBeets/download_ijrr_sugar_beet_2016_rosbag_data.sh
> ```

## Commands

### 1. Loading Datasets

The CLI entry-point is registered as
`mosaicolabs.datasets.ingest_rosbags`. Run it through `uv run`:

```bash
# Show all available options
uv run mosaicolabs.datasets.ingest_rosbags --help

# Inject a single dataset
uv run mosaicolabs.datasets.ingest_rosbags --datasets autoware
uv run mosaicolabs.datasets.ingest_rosbags --datasets sugarbeets
uv run mosaicolabs.datasets.ingest_rosbags --datasets uzh_fpv

# Inject multiple datasets in one go
uv run mosaicolabs.datasets.ingest_rosbags --datasets autoware --datasets sugarbeets

# Inject all datasets
uv run mosaicolabs.datasets.ingest_rosbags --all
```

Use `--n_bags` to limit how many bags are injected per dataset — useful
for smoke-testing without waiting for a full ingest:

```bash
uv run mosaicolabs.datasets.ingest_rosbags --datasets autoware --n_bags 3
```

---

### 2. Reconstructing Datasets

Previously ingested sequences can be pulled back out of Mosaico and rebuilt
as local rosbag files. This is useful to verify that data survives a
round-trip through the platform unchanged. The CLI entry-point
`mosaicolabs.datasets.reconstruct_rosbags` mirrors the loader interface:

```bash
# Show all available options
uv run mosaicolabs.datasets.reconstruct_rosbags --help

# Reconstruct a single dataset
uv run mosaicolabs.datasets.reconstruct_rosbags --datasets autoware
uv run mosaicolabs.datasets.reconstruct_rosbags --datasets sugarbeets
uv run mosaicolabs.datasets.reconstruct_rosbags --datasets uzh_fpv

# Reconstruct multiple datasets in one go
uv run mosaicolabs.datasets.reconstruct_rosbags --datasets autoware --datasets sugarbeets

# Reconstruct all datasets
uv run mosaicolabs.datasets.reconstruct_rosbags --all
```

Use `--n_sequences` to limit how many sequences are reconstructed per
dataset — useful for smoke-testing without waiting for a full round-trip:

```bash
uv run mosaicolabs.datasets.reconstruct_rosbags --datasets autoware --n_sequences 3
```

For every rosbag found under the dataset's `bags` directory, the command
derives the matching sequence name, downloads it from the Mosaico server and
writes it back out as a new rosbag under the dataset's `output` directory,
using the format set by `storage_plugin`. Existing files at the destination
are overwritten. `start_ns` / `end_ns` restrict the reconstructed time range
(see [Dataset Configuration](#dataset-configuration)).

---

### 3. Pruning Datasets

Sequences that have already been ingested can be removed from the Mosaico
server without touching the local rosbag files. The CLI entry-point
`mosaicolabs.datasets.delete_rosbags` mirrors the loader interface:

```bash
# Show all available options
uv run mosaicolabs.datasets.delete_rosbags --help

# Prune a single dataset
uv run mosaicolabs.datasets.delete_rosbags --datasets autoware
uv run mosaicolabs.datasets.delete_rosbags --datasets sugarbeets
uv run mosaicolabs.datasets.delete_rosbags --datasets uzh_fpv

# Prune multiple datasets in one go
uv run mosaicolabs.datasets.delete_rosbags --datasets autoware --datasets sugarbeets

# Prune all datasets
uv run mosaicolabs.datasets.delete_rosbags --all
```

Use `--n_bags` to limit how many sequences are pruned per dataset — useful
when you only want to free up a portion of the loaded data:

```bash
uv run mosaicolabs.datasets.delete_rosbags --datasets autoware --n_bags 3
```

The command lists all sequences currently loaded on the server and deletes
only the ones whose names match rosbag files found under the dataset's `bags`
directory. Sequences that belong to other datasets are never touched.

---

### 4. Checking Streaming Start

Measures how long it takes for each sequence currently loaded on the Mosaico
server to start streaming — useful as a quick performance smoke test. It
requires sequences to already be loaded (see [Loading Datasets](#1-loading-datasets)).
The CLI entry-point is `mosaicolabs.datasets.check_start_streaming`:

```bash
# Show all available options
uv run mosaicolabs.datasets.check_start_streaming --help

# Use a custom timeout (in seconds) before a stream is considered stuck
uv run mosaicolabs.datasets.check_start_streaming --timeout 2.0
```

Unlike the other commands, this one is not scoped by `--datasets`/`--all`: it
reports on
every sequence currently loaded on the server, regardless of which dataset
originally loaded it.

---

### 5. Timing Statistics (upload + reconstruction)

[`scripts/launch_timing_statistics.sh`](scripts/launch_timing_statistics.sh)
launches a detached `tmux` session that runs ingestion followed by
reconstruction, one dataset at a time, for a configurable list of datasets.
Use it when you want to collect combined upload and rosbag reconstruction
timing statistics across datasets in a single unattended run. See the
comment block at the top of the script for the full usage details
(configuration variables, log file locations, how to attach/detach from the
session).

```bash
bash scripts/launch_timing_statistics.sh
```

---

## Adding a New Dataset

Follow these steps to register a new ROS bag dataset.

### 1. Create the dataset folder

Create a new sub-directory under `src/Datasets/ros/` whose name will be used as
the dataset identifier, with a `dataset.toml` inside.

```
src/Datasets/ros/
└── MyDataset/
    └── dataset.toml
```

### 2. Configure the dataset

Set at least `bags` and `ros_distro` (see
[Dataset Configuration](#dataset-configuration) for every key). Take
`src/Datasets/ros/Autoware/dataset.toml` as a reference:

```toml
bags = "/mnt/datasets/bags/MyDataset"
ros_distro = "ROS2_JAZZY"  # or "ROS1_NOETIC", etc.

# Optional: restrict which topics are injected.
# Prefix a pattern with '!' to exclude it.
topics = [
    "/sensors/lidar/points",
    "/sensors/camera/*",
    "!/sensors/camera/raw",
]
```

### 3. Register the dataset in the CLI

Open `src/cli.py` and add one entry to `AVAILABLE_DATASET_MAP` — the key
is the name passed to `--datasets` (lowercase, underscores), the value is the
exact folder name:

```python
AVAILABLE_DATASET_MAP = {
    "autoware": "Autoware",
    "sugarbeets": "SugarBeets",
    "uzh_fpv": "UZH_FPV",
    "mydataset": "MyDataset",  # <-- add this
}
```

That's all. The CLI picks up the new entry automatically via `click.Choice`.

### 4. (Optional) Add a download script

If the bags are publicly available, add a shell script to the dataset folder
so other contributors can fetch them easily:

```
src/Datasets/ros/MyDataset/download_mydataset.sh
```

See `src/Datasets/ros/UZH_FPV/download_uzh_fpv.sh` for an example that uses `wget`
with resume support and a success/failure summary.

### 5. Verify the setup

```bash
# Check the new dataset appears in --help (it should be listed under --datasets choices)
uv run mosaicolabs.datasets.ingest_rosbags --help

# Smoke-test with a single bag
uv run mosaicolabs.datasets.ingest_rosbags --datasets mydataset --n_bags 1
```
