# Ankara Children's Co-Exposure Analysis

Reproducibility archive for the paper on co-exposure regimes in children's everyday outdoor places in Ankara, Turkey.

## Quick start

```bash
conda env create -f code/environment.yml
conda activate momepy_env
jupyter lab code/5-analysis/mfa_hcpc_analysis.ipynb
```

Run all cells. Reproduces the MFA decomposition, HCPC dendrogram, k=3 regime assignment, and 15 publication figures in `data/outputs/5-analysis/`.

## Structure

```
ankara_coexposure/
├── code/
│   ├── 1-morphometrics/                documentation of data construction
│   ├── 2-street_view_imagery/          documentation of data construction
│   ├── 3-unified_multi_exposure/       documentation of data construction
│   ├── 4-combined_exposure_dataset/    documentation of data construction
│   └── 5-analysis/                     re-runnable end-to-end on shipped data
└── data/outputs/4-combined_exposure_dataset/
    ├── final_dataset.csv               134 sites × 58 cols (no geometry)
    └── final_dataset.gpkg              134 sites × 59 cols (incl. geometry, EPSG:4326)
```

Folders 1–4 document how the analysis-ready dataset was constructed from raw building footprints, street networks, Street View imagery, and field-campaign measurements. Folder 5 is the analysis stage and reads `final_dataset.gpkg` directly.

## Shipped dataset

134 sites × 52 model variables (across 6 environmental domains) + identifiers + the published cluster label.

| Block | Cols | Source |
|---|---|---|
| Identifiers (`point_id`, `site_name`, `neighbourhood`, `lat`, `lon`, `geometry`) | 6 | site metadata |
| Streetscape morphometrics | 22 | folder 1 (momepy) |
| Social infrastructure (POIs) | 9  | folder 3 (Overture Maps) |
| NDVI + Green space | 3  | folder 3 (Sentinel-2 + OSM) |
| Land surface temperature | 2  | folder 3 (Landsat 8/9, spring + summer 2023) |
| Air quality | 6  | field-campaign passive samplers (NO₂/SO₂/O₃, winter + spring) |
| Visual environment (SVI) | 10 | folder 2 (Cityscapes segmentation) |
| `cluster` | 1  | published HCPC k=3 labels |

Folder 5 recomputes the cluster labels from the 52 model variables. The shipped `cluster` column allows the reproduction to be verified directly against the published result.

### Note on coordinates

The measurement sites were identified by children and may include locations linked to them, such as homes. To protect their anonymity, the coordinates in the shipped dataset (`lat`, `lon` and `geometry`) have been rounded to three decimal places (approximately 100 m) and do not show the exact locations of the sites. The analysis does not use the coordinates, so the rounding does not affect the reproduction: the regime labels recomputed from the shipped dataset match the published labels for all 134 sites. Exact coordinates are available from the corresponding author upon reasonable request.

## Data availability

Upstream raw inputs and intermediate outputs are available on reasonable request to the corresponding author:

- Raw building footprints and street centerlines for Ankara (folder 1)
- Street View panorama imagery and intermediate segmentation outputs (folder 2)
- Field-campaign measurements — NO₂/SO₂/O₃ passive samplers, PM, meteorology, traffic, proximity (folder 3)
- Pre-computed outputs of folders 1, 2, 3 for re-running individual stages without rebuilding the full pipeline

## Re-running upstream stages

Folders 2 and 3 require credentials set in Step 1 of each notebook:

| Folder | Variable | What |
|---|---|---|
| 2 | `GSV_API_KEY` | Google Street View Static API key |
| 2 | `DEVICE`      | `'cuda'` or `'cpu'` |
| 3 | `GEE_PROJECT` | Google Earth Engine project ID |

Folder 5 needs none of these.

## Citation

If you use this code or data, please cite the paper:

Tümtürk, O., Aydın, N., Gaga, E.O., Üzmez, Ö.Ö., Ozarlı, G., Çoban, A.B., Yıldırım, G., Severcan, Y.C., 2026. Co-exposure regimes at children's everyday places: A spatial-analytical framework for multi-domain environmental assessment. Health and Place, 103776. https://doi.org/10.1016/j.healthplace.2026.103776
