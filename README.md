# Joppa Preserve: Vegetation, Ash Trees and Air Quality

Python notebooks for a graduate class project in *AI for Environmental Social Science* (University of Texas at Dallas, Fall 2026). The project supports conservation planning at **Joppa Preserve**, a 296-acre (1.17 km²) preserve in the Great Trinity Forest, Dallas, Texas.

The study area is the preserve plus a **3-mile buffer** (about 76 km²).

| Objective | Question | Main notebook |
|---|---|---|
| 1. Vegetation and emerald ash borer (EAB) risk | Where is ash (the EAB host tree) most likely, and how has land cover changed? | `04_sentinel2_nlcd_ash_model.ipynb` |
| 2. Air quality (PM2.5) exposure | What PM2.5 levels does the local sensor record, and what sources and communities surround it? | `03_purpleair_clean.ipynb`, `05_objective2_context.ipynb` |

> **Read this first.** These are preliminary results from public data, without field checks. The ash map is a *relative likelihood* map, not a map of ash trees or of EAB infestation. The air-quality maps are *influence indexes* (where traffic and reported sources are), not measured PM2.5 concentrations.

---

## Workflows

![Notebook 04 workflow](figures/Workflow_Notebook04_Objective1.png)

![Notebook 05 workflow](figures/Workflow_Notebook05_Objective2.png)

---

## Notebooks

| Notebook | What it does | Main outputs |
|---|---|---|
| `01_naip_check_clip_figures` | Clips NAIP aerial images (2018, 2020, 2024) to the study area on a common grid and checks alignment. | Clipped images, first-look figures |
| `02_naip_features_forest` | Builds NAIP texture and greenness features. *The forest map here is a first attempt; use the feature maps only.* | Feature maps |
| `03_purpleair_clean` | Cleans hourly PM2.5 from PurpleAir sensor 123409, applies the EPA US-wide correction, and summarizes by day, month, year and hour. | Daily, monthly and annual tables; time-series and pattern figures |
| `04_sentinel2_nlcd_ash_model` | Land-cover change (NLCD 2014–2024), spring and fall greenness (Sentinel-2, 2016 and 2026), and a random forest model of where ash is likely. | Change tables and maps, NDVI maps, ash-likelihood map (low / medium / high) |
| `05_objective2_context` | Traffic influence map (TxDOT counts), point-source PM2.5 map (EPA NEI 2023), land cover and traffic around the sensor, EJScreen context. | Influence maps, sensor context tables, Objective 2 status table |

**Suggested run order:** 04 → 03 → 05. Notebooks 01 and 02 are optional (NAIP detail). Each notebook writes to its own `outputs<N>/` folder next to it.

---

## Getting started

### 1. Install the Python environment

With [conda](https://docs.conda.io) or mamba:

```bash
conda env create -f environment.yml
conda activate joppa
jupyter lab
```

**ArcGIS Pro users:** the notebooks also run in a clone of the ArcGIS Pro Python environment. That environment can have conflicting GDAL libraries (DLL errors from `rasterio.warp`, `pyogrio` or `fiona`), so notebooks 04 and 05 include pure-Python fallbacks for reading shapefiles and reprojecting rasters. In notebook 04, set `FORCE_PURE_PYTHON = True` to always use them.

### 2. Get the data

The data are **not** included in this repository (file sizes and data licenses). Download them from the sources below and put them in a `data/` folder next to `notebooks/`. Files are found **by name in any subfolder** of `data/`, so the folder layout does not have to match exactly.

| Dataset | Source | Years | File(s) the notebooks look for | Used in |
|---|---|---|---|---|
| Preserve boundary and 3-mile buffer | Project team | — | `Joppa.shp`, `Joppa_Buffer_3mi.shp` (the buffer is built from the boundary if missing) | all |
| Sentinel-2 Level-2A surface reflectance | ESA Copernicus | 2016-05-05, 2016-10-12, 2026-05-03, 2026-10-17 | 4 clipped GeoTIFFs in a `Sentinel2_3Mi` folder | 04 |
| NLCD Annual Land Cover (Collection 1 v2) | USGS / MRLC | 2014, 2018, 2024 | `Annual_NLCD_LndCov_YYYY_CU_C1V2.tif` (clipped to 3 miles) | 04, 05 |
| Lidar digital elevation model | <!-- add the source, e.g. TxGIO statewide lidar --> project data folder | 2019 | `lidar_2019_3mi.tif` | 04 |
| Ash tree observations | iNaturalist and project field app | to 2026 | `ash_observations_field_app.csv` | 04 |
| NAIP aerial imagery | USDA | 2018, 2020, 2024 | `Joppa_NAIP_YYYY.tif` | 01, 02 |
| PurpleAir sensor 123409, 60-minute averages | PurpleAir | Feb 2022 – Oct 2026 | `123409 2016-01-01 2026-10-26 60-Minute Average.csv` | 03 |
| TxDOT AADT count stations | TxDOT | 2025 | `TMB_RPT_SHORT_AADT_HIST.shp` | 05 |
| EPA National Emissions Inventory, facility-level point emissions, Dallas County | US EPA | 2023 | `2023 Facility-Level Data for Point  Emissions.xlsx` | 05 |
| EJScreen map exports (PM2.5, PM2.5 EJ index, demographic index, Superfund proximity) | US EPA | accessed 2 Nov 2026 | `joppa_*.pdf` in an `EJ Screen` folder | 05 |

### 3. Check the settings cell

Each notebook has one **Settings** cell near the top. It is the only cell you should need to edit:

- `DATA_DIR`: where the data are (default `../data`).
- File names, if yours differ from the table above.
- Notebook 05: `SENSOR_LAT, SENSOR_LON` (default `32.68689, -96.73784`, read from the PurpleAir map, approximate).

Run the first cell of each notebook before the others; it sets up the PROJ map-projection files.

---

## Key results (preliminary)

**Objective 1: vegetation and ash**
- Developed land in the study area grew from about 36.8 km² (2014) to 39.8 km² (2024); forest stayed near 22 km² overall, and forest inside the preserve grew from 0.66 to 0.80 km².
- The ash model separated ash locations from other tree cover moderately well on unseen 1 km blocks (spatial AUC about 0.68 to 0.79, depending on the model version). It is based on only 27 usable ash locations inside tree cover, so it is a starting guide for field checks, not a risk map.

**Objective 2: air quality**
- Estimated annual PM2.5 at the sensor was about 5 to 7 µg/m³ (2022–2026), and none of 1,624 valid days were above 35 µg/m³. The sensor's standard channels failed in 2023, so values were rebuilt from a working channel and calibrated to the EPA-corrected 2022 data. These are low-cost sensor estimates, not regulatory measurements.
- About 87% of the land within 500 m of the sensor is developed. The heaviest nearby traffic is on I-45 (about 86,000–98,000 vehicles a day at stations 1.4–2.6 km away). The largest reported point source nearby is the McCommas Bluff Landfill (about 52 tons of PM2.5 in 2023, about 2.2 km east of the sensor).
- On EJScreen, the neighborhoods around the preserve fall in the 95th–100th percentile for the demographic index and the 90th–95th percentile for the PM2.5 environmental justice index (classes read from map exports).

## Limitations

- **Ash observations** come from volunteers and a field app, so they cluster along trails and streets; many fall outside the model's tree-cover mask. No field validation was possible.
- **One air sensor** cannot show how PM2.5 varies across the preserve. The sensor's second channel has drifted since 2023, so recent values may partly reflect sensor aging.
- **Traffic** is from count stations (points), not road lines, so roads count only where TxDOT has a station.
- **Emissions** are reported point sources for 2023 only, without wind; the influence map shows distance to sources, not where pollution travels.
- **EJScreen** percentiles are relative rankings, read by eye from map exports.

**Next steps:** field checks of ash locations and City tree records; a nearby TCEQ regulatory monitor to check the sensor; more sensors across the study area; wind data and a road-line traffic file to build a PM2.5 exposure map.

---

## Methods references

- Barkjohn, K. K., Gantt, B., & Clements, A. L. (2021). Development and application of a United States-wide correction for PM2.5 data collected with the PurpleAir sensor. *Atmospheric Measurement Techniques*, 14, 4617–4637.
- Random forest models: scikit-learn (`RandomForestClassifier`), validated with spatial block cross-validation (`GroupKFold` on 1 km blocks).

## Repository layout

```
joppa-preserve-analysis/
├── README.md
├── LICENSE
├── environment.yml
├── .gitignore
├── figures/          workflow charts
├── notebooks/        01–05 (outputs are written to notebooks/outputs<N>/)
└── data/             not tracked: put the downloaded data here (see data/README.md)
```

## Team and acknowledgments

<!-- Add team members, the course instructor, and partner organizations here. -->
Prepared by students in *AI for Environmental Social Science*, University of Texas at Dallas, Fall 2026, for Dallas parks and conservation partners.

## License

Code: MIT License (see `LICENSE`). The data belong to their original providers and keep their own terms of use.
