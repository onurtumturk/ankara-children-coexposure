# 4 — Combined Exposure Dataset

Final consolidation. Concatenates the 7 per-neighbourhood outputs from folder 3, splits `Cankaya_Ceper` into Koru + Ahmet Taner Kislali, drops incomplete rows, and keeps only the 52 model variables plus a minimal set of identifiers — producing the clean analysis-ready dataset that folder 5 (MFA + HCPC) reads.

## Pipeline

```
data/outputs/3-unified_multi_exposure/Abidinpasa/combined_exposures.parquet
data/outputs/3-unified_multi_exposure/Barbaros/combined_exposures.parquet
data/outputs/3-unified_multi_exposure/Cankaya_Ceper/combined_exposures.parquet
data/outputs/3-unified_multi_exposure/Ertugulgazi/combined_exposures.parquet
data/outputs/3-unified_multi_exposure/Gokturk/combined_exposures.parquet
data/outputs/3-unified_multi_exposure/Peyamisafa/combined_exposures.parquet
data/outputs/3-unified_multi_exposure/Selcuklu/combined_exposures.parquet
                │
                ▼
   1. Concatenate the 7 files → 160 points × all columns
   2. Download OSM mahalle boundaries (Koru + Ahmet Taner Kislali)
   3. Reassign each of the 40 Cankaya_Ceper points to Koru or Ahmet Taner Kislali
        (point-in-polygon; boundary-gap points → nearest polygon)
   4. Define the 52 model variables across the 6 dimensions
   5. Drop 6 rows with no field-campaign match + 20 rows with any missing model variable
   6. Keep only 52 model variables + minimal identifiers
                │
                ▼
data/outputs/4-combined_exposure_dataset/final_dataset.{parquet,gpkg,csv}
   134 sites × 52 model variables + 7 identifiers, across 8 neighbourhoods
   → direct input to folder 5
```

## The 52 model variables

| Dimension | # | Variables |
|---|---|---|
| Streetscape morphometrics | 22 | `sb, built_coverage, par_tot, built_freq, H, HW, H_std, nodes_degree_1, nodes_degree_4, street_length, windingness, building_prevalence[0..9], building_type_simpson` |
| Social infrastructure (POI) | 9 | `education_count, health_count, sport_recreation_count, culture_arts_count, community_social_count, food_sustenance_count, transport_count, poi_total, poi_simpson` |
| NDVI + Green space | 3 | `ndvi_500m, green_count, green_area_m2` |
| Land surface temperature | 2 | `lst_spring_500m, lst_summer_500m` |
| Air quality | 6 | `kis_O3, kis_NO2, kis_SO2, ilkbahar_O3, ilkbahar_NO2, ilkbahar_SO2` |
| Visual environment (SVI) | 10 | `building, sky, road, terrain, person, car, fence, vegetation, wall, sidewalk` |
| **TOTAL** | **52** | |

## Identifiers kept

`point_id`, `site_name`, `neighbourhood` (8-way), `Bahseden_kisi_sayisi` (children-mention count), `lat`, `lon`, `geometry`.

## Required inputs

| Path | From |
|---|---|
| `data/outputs/3-unified_multi_exposure/{NEIGHBOURHOOD}/combined_exposures.parquet` × 7 | folder 3 |
| OSM `admin_level=9` boundaries for Çankaya district | downloaded via `osmnx` |

## Environment

`momepy_env` conda env with `geopandas`, `osmnx`, `matplotlib`.

## Run

Open `combined_exposure_dataset.ipynb` and run all cells top to bottom. Single run, no per-neighbourhood mode — this notebook operates on the combined output of folder 3 and produces the single analysis-ready file consumed by folder 5.
