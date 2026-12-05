# 5 — Analysis (MFA + HCPC)

Runs Multiple Factor Analysis (MFA) on the 52 model variables × 134 sites prepared in folder 4, then applies Hierarchical Clustering on Principal Components (HCPC) to identify three co-exposure regimes. Produces all publication figures and the final clustered dataset.

## Pipeline

```
data/outputs/4-combined_exposure_dataset/final_dataset.gpkg
   134 sites × (52 vars + 7 identifiers)
                │
                ▼
   1.  Setup
   2.  Load + verify (134 sites, 0 nulls, 8 neighbourhoods)
   3.  Define MFA variable groups (6 domains × 52 vars)
   4.  Run MFA  (prince.MFA, n_components=15, random_state=42)
   5.  Scree + cumulative variance              →  scree_cumulative
   6.  Group contributions per axis (vertical)  →  group_contributions_6axes
   7.  RV coefficients heatmap                  →  rv_coefficients_heatmap
   8.  Variable contributions (top 20 / axis)   →  variable_contributions_top20
   9.  Observation maps by neighbourhood        →  mfa_observation_maps_neighbourhood
   10. HCPC dendrogram (Ward on 6 components)   →  dendrogram_ward
   11. Optimal k — silhouette + gap + GMM BIC   →  k_selection_3criteria
   12. Silhouette detail (k = 2..6)             →  silhouette_detail_k2to6
   13. Final cluster labels (Ward + KMeans, k=3)
   14. HCPC k=3 in MFA space                    →  hcpc_k3_mfa_space
   15. Variable discrimination (η² + Cohen's d) →  variable_discrimination_eta2_cohend
   16. Radar profiles (3 clusters × 6 domains)  →  radar_plots_3clusters
   17. 9-panel variable colour maps (z-scored)  →  mfa_variable_colour_maps_zscore
   18. Full z-score heatmap (52 vars × 3 clust) →  full_heatmap_zscore
   19. Boxplots — 14 key variables              →  boxplots_14vars
   20. Cross-domain mechanism scatters (10)     →  cross_domain_scatters_10panel
   21. Save final dataset with clusters
                │
                ▼
data/outputs/5-analysis/
   ├── figures/   (all 15 publication figures, PNG + PDF, 300 dpi)
   └── final_dataset_with_clusters.{parquet,gpkg,csv}
       134 sites × (original cols + 52 z-scored vars + 6 MFA scores + cluster label)
```

## Key parameters (matches paper)

| Parameter | Value | Source |
|---|---|---|
| MFA components fitted | 15 | scree decay observed; first 6 carry signal |
| MFA components fed into HCPC | **6** | 6 axes capture ~70-80% cumulative variance |
| HCPC linkage | Ward | standard for compact, balanced clusters |
| Final k | **3** | consensus across silhouette + gap + GMM BIC |
| Label consolidation | KMeans seeded from Ward centroids | improves silhouette without changing regime structure |
| Random seeds | 42 (MFA, KMeans, GMM, gap statistic refs) | reproducibility |

## Required inputs

| Path | From |
|---|---|
| `data/outputs/4-combined_exposure_dataset/final_dataset.gpkg` | folder 4 |

## Environment

`momepy_env` conda env with additional: `prince` (`pip install prince`), `seaborn`. Already in the global env spec.

## Run

Open `mfa_hcpc_analysis.ipynb` and run all cells top to bottom. Single run, no per-neighbourhood mode. All figures save automatically to `data/outputs/5-analysis/figures/`.
