# Week 13 Submission Checklist

## Core Notebook

- [x] Main notebook: `ARIA_v9_Cloud_Engine_Taroko_Week13.ipynb`
- [x] Notebook-style script: `ARIA_v9_Cloud_Engine_Taroko_Week13.py`
- [x] GEE authorization and initialization verified
- [x] Xiulin / Taroko AOI used instead of Hualien City demo AOI
- [x] Static preview gallery embedded in notebook
- [x] geemap widget outputs removed to avoid render errors

## Task 1 — Sentinel-2 NDVI Time Series

- [x] Sentinel-2 L2A Harmonized collection filtered
- [x] SCL-based cloud mask implemented
- [x] Monthly NDVI table exported
- [x] NDVI time-series figure saved
- [x] NDVI spread figure saved
- [x] Earthquake marker at 2024-04-03 shown
- [x] Figure note added: AOI mean NDVI does not show a clear post-earthquake drop; localized loss is better captured by ΔNDVI maps

## Task 2 — Three-Phase NDVI Composite and ΔNDVI

- [x] pre_eq, post_eq, and post_dam median composites created
- [x] delta_eq, delta_dam, and delta_total maps created
- [x] ΔNDVI < -0.15 area table exported
- [x] Static NDVI and ΔNDVI quicklook figures saved
- [x] geemap screenshots and HTML maps exported

## Task 3 — Sentinel-1 SAR

- [x] Sentinel-1 VV collection filtered
- [x] VV time-series table exported
- [x] VV time-series figure saved
- [x] pre_vv, post_vv, and delta_vv maps created
- [x] NDVI + SAR high-confidence change area calculated
- [x] Static SAR quicklook figures saved
- [x] geemap screenshots and HTML maps exported

## Task 4 — Export and Summary

- [x] `taroko_ndvi_post_eq_2024.tif` exported to Google Drive
- [x] `taroko_delta_ndvi_eq_2024.tif` exported to Google Drive
- [x] Google Drive `GEE_Exports` folder link added to README
- [x] Export status table saved
- [x] Integration summary completed
- [x] Final reflection completed
- [x] Google Drive screenshot prepared manually

## Bonus

- [ ] Bonus 1 InSAR reading exercise completed
- [x] Bonus 2 NDVI time-lapse GIF created
- [x] Bonus 2 GIF interpretation added

## Remaining Manual Item

- [ ] Fill Bonus 1 InSAR answers if pursuing the full bonus.
