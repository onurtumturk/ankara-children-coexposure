# Data

One file ships with this archive: the analysis-ready combined exposure dataset that feeds the MFA + HCPC stage in `code/5-analysis/`.

## Shipped

```
data/outputs/4-combined_exposure_dataset/
├── final_dataset.csv         134 rows × 58 columns (no geometry)
└── final_dataset.gpkg        134 rows × 59 columns (with geometry, EPSG:4326)
```

134 measurement sites × 52 model variables + 6 identifiers + 1 cluster label, across 8 neighbourhoods. See the top-level `README.md` for the full schema.

Coordinates (`lat`, `lon` and `geometry`) have been rounded to three decimal places (approximately 100 m) to protect the anonymity of the children who identified the sites, and do not show exact locations. Exact coordinates are available from the corresponding author upon reasonable request.

## Not shipped

Available on reasonable request to the corresponding author:

| What | Goes in |
|---|---|
| Raw `buildings.gpkg`, `streets.gpkg` for Ankara | `data/inputs/` |
| Per-neighbourhood `measurement_points/*.gpkg` (7 files) | `data/inputs/measurement_points/` |
| `field_data.xlsx` — NO₂/SO₂/O₃, PM, meteorology, traffic, proximity | `data/inputs/field_campaign/` |
| Street View panoramas, perspective views, segmentation rasters (terabyte-scale, locally stored) | `data/outputs/2-street_view_imagery/{N}/` |
| Pre-computed `street_streetscape.parquet` (folder 1 output) | `data/outputs/1-morphometrics/` |
| Per-neighbourhood `combined_exposures.parquet` (folder 3 outputs) | `data/outputs/3-unified_multi_exposure/{N}/` |

## Reproducing the analysis

`final_dataset.gpkg` is the only file required to run `code/5-analysis/mfa_hcpc_analysis.ipynb` end-to-end. Folder 5 writes its own outputs (cluster labels, MFA scores, 15 publication figures) to `data/outputs/5-analysis/`.
