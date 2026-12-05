# 1 — Morphometrics

Produces the streetscape morphometrics layer used as morphological input to the unified multi-exposure stage (`3-unified_multi_exposure`).

## Pipeline

```
data/inputs/buildings.gpkg          raw building footprints with height_v2, floors
data/inputs/streets.gpkg            raw street centerlines
                │
                ▼
   1. Preprocess buildings (drop <30 m², join narrow adjacent and islands)
   2. Compute 22 building-scale morphometric variables
   3. Standardise + GMM (k = 10) → building type label per building
   4. momepy.Streetscape with category_col = building_type_k10
                │
                ▼
data/outputs/1-morphometrics/street_streetscape.parquet
   ~114,960 streets × 87 columns
   (77 streetscape variables + 10 building_prevalence[0..9])
```

## The 22 building metrics that drive GMM

```
floors, height_v2, area, volume, perimeter,
form_factor, volume_facade_ratio, circular_compactness,
corners, squareness, equivalent_rectangular_index, elongation,
centroid_corner_std, centroid_corner_mean, orientation,
shared_walls_ratio, alignment_of_neighbors, mean_neighbor_distance,
perimeter_wall, mean_interbuilding_distance, building_adjacency,
building_longest_axis
```

## Required raw inputs

| File | CRS | Required columns |
|---|---|---|
| `data/inputs/buildings.gpkg` | EPSG:32636 | `geometry`, `height_v2`, `floors` |
| `data/inputs/streets.gpkg`   | EPSG:32636 | `geometry` |

Both layers cover the entire Ankara metropolitan area.

## Environment

`momepy_env` conda env: `geopandas`, `momepy`, `libpysal`, `scikit-learn`, `matplotlib`.

## Run

Open `morphometrics_pipeline.ipynb` and run all cells top to bottom.
