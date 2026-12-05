# 3 — Unified Multi-Exposure

This is the stage where all exposure aspects come together at the measurement-point level. Reads the morphometrics layer from folder 1 and the SVI segmentation ratios from folder 2, computes POIs / NDVI / Green Space / LST from external sources, and merges the field-campaign air-pollution + meteorology + traffic + proximity variables — producing one combined exposure record per measurement point.

## Pipeline

```
data/inputs/measurement_points/{NEIGHBOURHOOD}.gpkg
data/outputs/1-morphometrics/street_streetscape.parquet         from folder 1
data/outputs/2-street_view_imagery/{NEIGHBOURHOOD}/
                              result_{NEIGHBOURHOOD}.parquet     from folder 2
data/inputs/field_campaign/field_data.xlsx                       field campaign
                │
                ▼
   1.  Setup
   2.  Load points + 1500 m selection box
   3.  Load streetscape morphometrics (folder 1) + build street graph
   4.  Aggregate morphometrics to each point (500 m network catchment, length-weighted mean + Simpson)
   5.  POIs    — Overture Maps, 7 groups, 500 m catchment + 30 m snap, counts + Simpson
   6.  NDVI    — Sentinel-2 GEE, 200 m + 500 m Euclidean, Mar–Apr 2023
   7.  Green   — OSM polygons, 500 m network catchment, count + clipped area
   8.  LST     — Landsat 8/9 GEE, 200 m + 500 m, spring + summer 2023
   9.  Load SVI segmentation ratios (folder 2 output for this neighbourhood)
   10. Load field-campaign slice (filter by site_name)
   11. Assemble + save combined per-neighbourhood dataset
                │
                ▼
data/outputs/3-unified_multi_exposure/{NEIGHBOURHOOD}/combined_exposures.{parquet,gpkg,csv}
   one row per measurement point with all 6 exposure dimensions
   + air pollution + meteo + traffic + proximity
```

## Run mode

Run once per neighbourhood. Change `NEIGHBOURHOOD` in Step 1 and rerun. Seven inputs:

```
Abidinpasa, Barbaros, Cankaya_Ceper, Ertugulgazi, Gokturk, Peyamisafa, Selcuklu
```

(`Cankaya_Ceper` is one combined area for Koru + Ahmet Taner Kislali; the split happens in folder 4.)

## Required inputs

| Path | From |
|---|---|
| `data/inputs/measurement_points/{NEIGHBOURHOOD}.gpkg` | raw |
| `data/outputs/1-morphometrics/street_streetscape.parquet` | folder 1 |
| `data/outputs/2-street_view_imagery/{NEIGHBOURHOOD}/result_{NEIGHBOURHOOD}.parquet` | folder 2 |
| `data/inputs/field_campaign/field_data.xlsx` | raw (field campaign) |
| Google Earth Engine project | set `GEE_PROJECT` in Step 1 |
| `overturemaps` CLI | `pip install overturemaps` |

## Environment

`momepy_env` conda env, plus `earthengine-api`, `geemap`, `osmnx`, `overturemaps`.

## Run

Open `unified_multi_exposure.ipynb`, set `NEIGHBOURHOOD` + `GEE_PROJECT` in Step 1, run all cells. Repeat for each of the 7 neighbourhoods. After all 7 have produced their `combined_exposures.parquet`, proceed to folder 4 to concatenate, split Cankaya_Ceper, and produce the analysis-ready combined exposure dataset.
