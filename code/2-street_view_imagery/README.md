# 2 — Street View Imagery

Produces Cityscapes semantic-segmentation pixel ratios at each measurement point, aggregated over a 500 m street-network catchment.

## Pipeline

```
data/inputs/measurement_points/{NEIGHBOURHOOD}.gpkg
data/outputs/1-morphometrics/street_streetscape.parquet
                │
                ▼
  1. Boundary box around points (750 m margin)
  2. GSV metadata download (50 m sampling, 100 m grid)
  3. Add capture dates → temporal filter (year >= 2018, Apr–Oct)
  4. Spatial thinning (75 m minimum spacing, newest-first)
  5. Download panoramas (zoom 2, full 360°) → 4 perspective views per panorama
  6. Quality classifier → drop "very poor" / "slightly poor"
  7. Cityscapes semantic segmentation (19 classes)
  8. Aggregate 4 views → 1 record per panorama
  9. 500 m street-network catchment per measurement point → mean segmentation ratios
                │
                ▼
data/outputs/2-street_view_imagery/{NEIGHBOURHOOD}/result_{NEIGHBOURHOOD}.parquet
   one row per measurement point
   columns: all original point fields + 19 Cityscapes pixel ratios + n_panoramas
```

## Run mode

Run the notebook once per neighbourhood. Change `NEIGHBOURHOOD` in Step 1 (and rerun all cells):

```
Abidinpasa
Barbaros
Cankaya_Ceper
Ertugulgazi
Gokturk
Peyamisafa
Selcuklu
```

**Note on `Cankaya_Ceper`**: this single input covers two administrative neighbourhoods, Koru and Ahmet Taner Kislali. They are kept together for SVI processing because their measurement points share one contiguous catchment area; the split into two neighbourhoods happens in folder `4-combined_exposure_dataset`.

## Required inputs

| File | Required |
|---|---|
| `data/inputs/measurement_points/{NEIGHBOURHOOD}.gpkg` | EPSG:32636, includes `point_id` |
| `data/outputs/1-morphometrics/street_streetscape.parquet` | output of folder `1-morphometrics` |
| Google Street View Static API key | set `GSV_API_KEY` in Step 1 |

## Environment

`momepy_env` conda env plus `zensvi` and `torch`. A CUDA GPU is strongly recommended — the SVI segmentation step processes ~3000 perspective images per neighbourhood. Set `DEVICE = 'cuda'` in Step 1 if a GPU is available; change to `'cpu'` to run on CPU (orders of magnitude slower, several hours per neighbourhood).

## Run

Open `svi_pipeline.ipynb`, set `NEIGHBOURHOOD` + `GSV_API_KEY` + `DEVICE` in Step 1, run all cells. Repeat for each of the 7 neighbourhoods.
