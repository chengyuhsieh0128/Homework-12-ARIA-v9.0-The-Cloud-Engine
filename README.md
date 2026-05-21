# ARIA v9.0 — The Cloud Engine

NTU Remote Sensing & Spatial Information Analysis Week 13 homework.

This repository contains a Google Earth Engine based notebook for cloud-scale vegetation and SAR time-series analysis over the **Xiulin / Taroko Study Area（秀林／太魯閣研究區）**. The workflow upgrades earlier single-scene / local processing tasks into ARIA v9.0: cloud preprocessing, multi-year time series, median composites, NDVI + SAR cross-validation, and GeoTIFF export.

## Study Area

- Area: Xiulin / Taroko Study Area（秀林／太魯閣研究區）
- AOI BBOX: `[121.34526379253053, 24.046021742135874, 121.85149217685861, 24.35767637905926]`
- Event date: `2024-04-03`
- GEE project: `gmailapi-493513`
- Drive export folder: [`GEE_Exports`](https://drive.google.com/drive/u/0/folders/13aBuBjnCY5I15-4hqpRINSawOPq4123m)

## Main Files

```text
.
├── ARIA_v9_Cloud_Engine_Taroko_Week13.ipynb   # Main executed notebook
├── ARIA_v9_Cloud_Engine_Taroko_Week13.py      # Notebook-style script version
├── Homework-Week13.md                         # Original homework requirement
├── README.md                                  # Repository overview
├── requirements.txt                           # Python environment dependencies
├── SUBMISSION_CHECKLIST.md                    # Final submission checklist
├── output_figures/                            # Figures, maps, GIF, geemap screenshots
├── output_tables/                             # CSV tables and analysis notes
└── output_exports_notes/                      # GEE export status and geemap HTML files
```

## Key Outputs

### Figures

- `output_figures/task1_ndvi_timeseries.png`
- `output_figures/task1_ndvi_spread.png`
- `output_figures/task2_ndvi_three_phase_composites.png`
- `output_figures/task2_delta_ndvi_maps.png`
- `output_figures/task2_ndvi_composites_delta_maps.png`
- `output_figures/task3_s1_vv_timeseries.png`
- `output_figures/task3_sentinel1_vv_delta_maps.png`
- `output_figures/task3_delta_vv_map.png`
- `output_figures/taroko_ndvi_timelapse.gif`

### geemap Screenshots

- `output_figures/geemap_01_study_area_aoi_screenshot.png`
- `output_figures/geemap_04_task2_delta_eq_focus_screenshot.png`
- `output_figures/geemap_05_task2_three_phase_focus_screenshot.png`
- `output_figures/geemap_06_task3_high_conf_focus_screenshot.png`

### Tables

- `output_tables/task1_ndvi_monthly_timeseries.csv`
- `output_tables/task2_delta_ndvi_area.csv`
- `output_tables/task3_s1_vv_timeseries.csv`
- `output_tables/task3_high_conf_change_area.csv`
- `output_tables/validation_report.csv`

## Result Summary

- Sentinel-2 images processed: `291`
- Sentinel-1 VV images processed: `146`
- Monthly NDVI rows: `75`
- Valid monthly NDVI rows: `72`
- Missing months: `2022-01`, `2022-02`, `2024-05`
- `delta_eq < -0.15`: about `7740.1 ha`
- `delta_dam < -0.15`: about `6257.7 ha`
- `delta_total < -0.15`: about `6839.0 ha`
- NDVI + SAR high-confidence change area: about `537.4 ha`

The AOI-wide mean NDVI does not show a strong post-earthquake drop, so the interpretation focuses on spatially localized loss shown in the ΔNDVI maps and cross-validated with Sentinel-1 VV changes.

## GeoTIFF Exports

The required Google Drive exports were completed in `GEE_Exports`:

- `taroko_ndvi_post_eq_2024.tif`
- `taroko_delta_ndvi_eq_2024.tif`

Google Drive folder for exported GeoTIFFs:
[`GEE_Exports`](https://drive.google.com/drive/u/0/folders/13aBuBjnCY5I15-4hqpRINSawOPq4123m)

The Drive screenshot should be included in the final homework submission. The GeoTIFF files are intentionally not stored in this repository because they are exported to Google Drive.

## Running the Notebook

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

Run the notebook in Jupyter / VS Code / Colab. The notebook uses cached CSV/PNG/GIF outputs by default after results exist. Set `FORCE_RECOMPUTE = True` only if you intentionally want to rerun the full GEE reducers and thumbnail generation.

Earth Engine authentication is required:

```python
ee.Authenticate()
ee.Initialize(project="gmailapi-493513")
```

## Notes

- The notebook includes a static preview gallery to avoid geemap widget rendering problems on GitHub or VS Code.
- geemap interactive maps are also exported as HTML files under `output_exports_notes/`.
- Generated logs, cache folders, local credentials, and downloaded GeoTIFFs are excluded by `.gitignore`.
