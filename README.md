# Chesapeake station tools

A small geopandas project used for an in-class demonstration of AI-assisted development (GEOG 49076/59076/79076, Spatial Programming, Kent State). It is deliberately tiny: two data files, a rules file, and a `src/` package that starts empty. The demo is a coding agent being handed a problem and the data, writing the code, and then being asked to prove the code is right.

## Layout

```
ai_assisted_demo/
  DEMO.md              the six steps of the demo, for the audience
  AGENTS.md            rules the coding agent reads before it touches anything
  .agent/rules/        the same rules, where Antigravity looks for workspace rules
  data/
    cbw_stations.geojson   166 Chesapeake Bay tidal monitoring stations, EPSG:4326
    cbw_counties.geojson   205 counties and independent cities in the watershed, EPSG:4269
  src/                 implementation goes here (empty at the start of the demo)
  requirements.txt
```

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## The two problems

1. How many monitoring stations fall in each county? Every county should appear in the answer, including the ones with none.
2. Draw a 500-meter buffer around each station.

Both were done by hand in class, so the audience already knows what a right answer looks like: 205 counties, 42 of them with at least one station, 17 in the District of Columbia, 166 stations in total. A 500-meter buffer should have an area near 785,398 square meters.

## Data

Both files are copies of the course's Part 2 data. Station metadata has 23 rows with a null `station_type` and `waterbody`; one station (`TF3.1`) sits in open water outside every county polygon, and one (`TF1.6`) falls inside two overlapping county polygons.
