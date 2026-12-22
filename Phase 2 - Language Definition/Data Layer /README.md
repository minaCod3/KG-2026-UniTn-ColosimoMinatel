# Data Directory & Pipeline Execution Guide

This repository contains all required **input** and **output** data files, **except for files larger than 100 MB**, which are excluded from version control and downloaded automatically by the corresponding notebooks on first run.

## Directory Structure

All inputs and outputs are separated into dedicated folders:

- **`data/input/`** — Raw input datasets (including files automatically downloaded on first run).
- **`data/output/`** — Cleaned datasets, intermediate tables, and final pipeline outputs.

## Excluded Large Files (> 100 MB)

The following files are not stored in this repository and will be downloaded automatically when executing their respective notebooks:

- **`data/input/d6_trenitalia_netex.xml`** (Trenitalia NeTEx feed)
  - Downloaded and decompressed automatically from the `.xml.gz` archive by `D6.ipynb` if missing.
- **`data/input/d8_osm_northeast.osm.pbf`** (Geofabrik Northeast Italy OSM extract, ~628 MB)
  - Downloaded automatically via streaming request by `WalkingDistance.ipynb` if missing.

> **Note:** An active internet connection is required the first time `D6.ipynb` or `WalkingDistance.ipynb` is run. Subsequent executions reuse the local files and generated caches without re-downloading.

## Execution Order

Run the notebooks sequentially by phase:

1. **Phase 1** — Run first to prepare the foundational data.
2. **Phase 2** — Run after Phase 1. All notebooks in Phase 2 are **independent** of one another and can be executed **in parallel**.
3. **Phase 3** — Run after all Phase 2 notebooks have completed.
4. **Phase 4** — Run last to produce the final outputs.
