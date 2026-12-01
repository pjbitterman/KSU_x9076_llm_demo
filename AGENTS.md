# Rules for coding agents working in this repository

Read this file before changing anything.

## What this project is

A small geopandas project: two data files in `data/` and an implementation package in `src/`. Write code a second-year GIS student can read.

## How to work

1. Before writing code, state your plan in a few lines: which files you will read, which CRS you will work in, and what the output will look like.
2. Keep each function in its own module under `src/`, with a short docstring that says what it returns and in what CRS.
3. Run the code you write and report the output verbatim. Do not describe a result you did not produce.
4. Use `geopandas` and `shapely` only. Do not add dependencies.
5. Do not modify or regenerate anything in `data/`.

## Spatial rules

- Print or log the CRS of every layer you load. If two layers will be joined, reproject one to match the other first.
- Any distance, buffer, or area operation must run in a projected CRS with units of meters. `EPSG:4326` and `EPSG:4269` are geographic (degrees); never buffer or measure in them.
- Spatial joins use an explicit `predicate=`. Say in a comment why you chose `within` or `intersects`.
- After a join, check the row count against the input and say what happened to unmatched or duplicated rows.
- Counts for groups with no members must be kept as zeros, not dropped.

## Style

- `snake_case` names, f-strings for formatted output, no bare `print` of unlabeled numbers.
- No code in comments. A comment says why, not what.
- Do not leave scratch files, notebooks, or exports in the repository.
