# Data folder

Put the downloaded data here. Nothing in this folder except this file is tracked by git.

The notebooks look for each file **by name in any subfolder** of `data/`, so the layout below is a suggestion, not a requirement. The full list of datasets, sources and years is in the main [README](../README.md#2-get-the-data).

```
data/
├── Joppa.shp (+ .shx, .dbf, .prj)          preserve boundary
├── Joppa_Buffer_3mi.shp (+ companions)      optional; built from the boundary if missing
├── Sentinel2_3Mi/                           4 clipped Sentinel-2 images
├── NLCD/                                    Annual_NLCD_LndCov_2014/2018/2024_CU_C1V2.tif
├── Lidar/                                   lidar_2019_3mi.tif
├── ash_observations_field_app.csv
├── NAIP/                                    Joppa_NAIP_2018/2020/2024.tif (notebooks 01 and 02 only)
├── Purple_Air/                              123409 2016-01-01 2026-10-26 60-Minute Average.csv
├── TxDOT_AADT/                              TMB_RPT_SHORT_AADT_HIST.shp (+ companions)
├── NEI/                                     2023 Facility-Level Data for Point  Emissions.xlsx
└── EJ Screen/                               joppa_pm2.5.pdf, joppa_pm2.5_env_justice.pdf,
                                             joppa_demographic.pdf, joppa_superfund.pdf
```

Notes
- Shapefiles need their companion files (`.shx`, `.dbf`, `.prj`) in the same folder. Unzip downloads first.
- If two files have the same name (for example an NLCD file in both a full and a `3-mile` folder), the notebooks prefer the one in a folder whose name contains `3mi` or `3-mile`.
