# Code

Five-stage analytical pipeline. Each numbered folder is one stage; its output feeds the next stage's input.

## Pipeline overview

```
                    ┌─────────────────────────────────────────────────────┐
RAW                 │  data/inputs/buildings.gpkg                         │
INPUTS              │  data/inputs/streets.gpkg                           │
                    │  data/inputs/measurement_points/{NEIGHBOURHOOD}.gpkg│
                    │  data/inputs/field_campaign/field_data.xlsx         │
                    └────────────────────────┬────────────────────────────┘
                                             │
              ┌──────────────────────────────┼─────────────────────────────┐
              │                              │                             │
              ▼                              ▼                             │
 ┌────────────────────────┐    ┌─────────────────────────┐                 │
 │  1 — MORPHOMETRICS     │    │  2 — STREET VIEW        │                 │
 │  (run once)            │    │     IMAGERY             │                 │
 │                        │    │  (run 7×, one per       │                 │
 │  raw buildings + streets│    │   neighbourhood)        │                 │
 │     │                  │    │     │                   │                 │
 │     ▼                  │    │     ▼                   │                 │
 │  preprocess →          │    │  GSV download →         │                 │
 │  22 building metrics → │    │  perspective views →    │                 │
 │  GMM (k=10) →          │    │  quality filter →       │                 │
 │  streetscape           │    │  Cityscapes seg →       │                 │
 │  morphometrics         │    │  catchment aggregation  │                 │
 │     │                  │    │     │                   │                 │
 │     ▼                  │    │     ▼                   │                 │
 │  street_streetscape    │    │  result_{N}.parquet     │                 │
 │  .parquet              │    │                         │                 │
 │  (114k streets × 87)   │    │  (Cityscapes ratios)    │                 │
 └────────────┬───────────┘    └──────────┬──────────────┘                 │
              │                           │                                │
              └─────────────┐    ┌────────┘                                │
                            ▼    ▼                                         │
                  ┌──────────────────────────────┐                         │
                  │  3 — UNIFIED MULTI-EXPOSURE  │                         │
                  │  (run 7×, one per            │ ◄───────────────────────┘
                  │   neighbourhood)             │     field_data.xlsx
                  │                              │
                  │  morphometrics +             │
                  │     POIs (Overture) +        │
                  │     NDVI (S2 GEE) +          │
                  │     green (OSM) +            │
                  │     LST (Landsat GEE) +      │
                  │     SVI +                    │
                  │     field campaign           │
                  │     │                        │
                  │     ▼                        │
                  │  combined_exposures          │
                  │  .parquet per neighbourhood  │
                  └──────────────┬───────────────┘
                                 │
                                 ▼
                  ┌──────────────────────────────┐
                  │  4 — COMBINED EXPOSURE       │
                  │      DATASET                 │
                  │  (run once)                  │
                  │                              │
                  │  concat 7 neighbs →          │
                  │  Cankaya_Ceper split         │
                  │  (Koru + ATK) →              │
                  │  drop incomplete →           │
                  │  keep 52 model vars          │
                  │     │                        │
                  │     ▼                        │
                  │  final_dataset.{csv,gpkg}    │
                  │  134 × (52 vars + 7 ids)     │
                  │  across 8 neighbourhoods     │
                  └──────────────┬───────────────┘
                                 │
                                 ▼
                  ┌──────────────────────────────┐
                  │  5 — ANALYSIS (MFA + HCPC)   │
                  │  (run once)                  │
                  │                              │
                  │  Multiple Factor Analysis →  │
                  │  Ward dendrogram + KMeans →  │
                  │  k=3 co-exposure regimes →   │
                  │  15 publication figures      │
                  │     │                        │
                  │     ▼                        │
                  │  final_dataset_with_clusters │
                  │  .parquet                    │
                  │  (134 sites + cluster label) │
                  └──────────────────────────────┘
```

## Folder index

| # | Folder | Run mode | Reads | Writes |
|---|---|---|---|---|
| 1 | `1-morphometrics` | once | `buildings.gpkg`, `streets.gpkg` | `street_streetscape.parquet` |
| 2 | `2-street_view_imagery` | ×7 per neighbourhood | `measurement_points/{N}.gpkg` + folder 1 output | `result_{N}.parquet` |
| 3 | `3-unified_multi_exposure` | ×7 per neighbourhood | folders 1 + 2 outputs, `field_data.xlsx` | `combined_exposures.parquet` per neighbourhood |
| 4 | `4-combined_exposure_dataset` | once | the seven `combined_exposures.parquet` files | `final_dataset.{csv,gpkg}` (134 × 52 vars + ids) |
| 5 | `5-analysis` | once | `final_dataset.gpkg` *(shipped with this archive)* | MFA + HCPC, k=3 regimes, 15 publication figures |

Run order: 1 → 2 (×7) → 3 (×7) → 4 → 5. Seventeen notebook runs end to end.

## Required raw inputs

The `data/` folder is not bundled with this code release; available on reasonable request. Expected layout:

```
data/
├── inputs/
│   ├── buildings.gpkg                  Ankara-wide footprints      (folder 1)
│   ├── streets.gpkg                    Ankara-wide centerlines     (folder 1)
│   ├── measurement_points/{N}.gpkg     7 files, one per neighbourhood (folders 2, 3)
│   └── field_campaign/field_data.xlsx  passive samplers + meteo + traffic (folder 3)
└── outputs/                            written by the notebooks
    ├── 1-morphometrics/
    ├── 2-street_view_imagery/
    ├── 3-unified_multi_exposure/
    ├── 4-combined_exposure_dataset/
    └── 5-analysis/
```

### Column requirements

| File | CRS | Required columns |
|---|---|---|
| `buildings.gpkg` | EPSG:32636 | `geometry`, `height_v2`, `floors` |
| `streets.gpkg` | EPSG:32636 | `geometry` |
| `measurement_points/{N}.gpkg` | EPSG:32636 | `geometry`, `site_name`, `neighbourhood`, `lat`, `lon` |
| `field_data.xlsx` (sheet 0) | — | `Saha_Icin_Kisa_KOD` (merge key), 6 gas pollutants (`kis_O3, kis_NO2, kis_SO2, ilkbahar_O3, ilkbahar_NO2, ilkbahar_SO2`), PM, meteorology |

## External services

| Service | Used by | Setup |
|---|---|---|
| Google Street View Static API | folder 2 | API key (paid), set `GSV_API_KEY` in Step 1 |
| Google Earth Engine | folder 3 | GEE project, set `GEE_PROJECT` in Step 1, run `ee.Authenticate()` once |
| Overture Maps CLI | folder 3 | `pip install overturemaps` |
| OpenStreetMap (via osmnx) | folders 3, 4 | none (public) |

## Compute

| Folder | Heaviest step | Hardware |
|---|---|---|
| 1 | momepy streetscape over 114k streets | 32 GB RAM, CPU (hours) |
| 2 | Cityscapes segmentation on ~3000 images per neighbourhood | **CUDA GPU recommended** |
| 3 | GEE reductions + Overture download + Dijkstra catchments | 16 GB RAM, CPU |
| 4 | OSM download + point-in-polygon | minimal |
| 5 | MFA + gap statistic + figures | 8 GB RAM, CPU |

## Environment

```bash
conda env create -f environment.yml
conda activate momepy_env
```

## Configuration

Three variables, all in Step 1 of the relevant notebook:

| Folder | Variable | Value |
|---|---|---|
| 2 | `GSV_API_KEY` | your Google Street View Static API key |
| 2 | `DEVICE` | `'cuda'` or `'cpu'` |
| 3 | `GEE_PROJECT` | your Google Earth Engine project ID |

Folders 2 and 3 also use a `NEIGHBOURHOOD` variable in Step 1 — change it for each run. Values:
`Abidinpasa, Barbaros, Cankaya_Ceper, Ertugulgazi, Gokturk, Peyamisafa, Selcuklu`.

## Final outputs (folder 5)

- `data/outputs/5-analysis/final_dataset_with_clusters.{parquet,gpkg,csv}` — 134 sites enriched with 52 z-scored variables, 6 MFA component scores, cluster label
- `data/outputs/5-analysis/figures/` — 15 publication figures (PNG 300 dpi + PDF):
  scree + cumulative variance, group contributions, RV coefficients, variable contributions, MFA observation maps, Ward dendrogram, k-selection (silhouette/gap/BIC), silhouette detail, HCPC k=3 in MFA space, variable discrimination (η² + Cohen's d), radar profiles, variable colour maps, full z-score heatmap, boxplots, cross-domain scatters

## Citation

If you use this code, please cite the paper (citation to be added on acceptance).
