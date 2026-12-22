# Reforestation suitability in Desha County, Arkansas

Screening for afforestation and reforestation (ARR) carbon projects in the Lower Mississippi Alluvial Valley. The workflow:

1. finds farmland that has not been forest for at least 10 years;
2. ranks it for planting bottomland hardwoods;
3. groups the best land into blocks of 40 acres or more;
4. estimates what a planted oak stand would store, using the USDA Forest Service's Forest Vegetation Simulator (FVS).

Project page: https://sandy9687.github.io/projects/arr-reforestation-lmav/

This is a screening study, not a carbon project. A real project checks land-use history and title field by field, sets a baseline, and deducts for leakage and risk under the registry's rules.

## Results (Desha County)

| Step | Acres |
|---|---|
| County land and water | 519,888 |
| Not forest in any year 2012 to 2021 (CDL) | 332,832 |
| Farmed in 2021 and in 8 or more of the 10 years | 274,290 |
| Not trees, water or built in 2023 (Impact Observatory) | 267,852 |

- Priority classes: high 24,007 acres, medium 50,989, low 192,856.
- There are 258 blocks of 40 acres or more of high and medium land, covering 64,998 acres. These blocks contain 21,602 of the high-priority acres.
- FVS Southern variant, planted mix of 302 trees per acre at 70% survival, median FIA site index 80:
  - 9.6 t CO2e per acre of live-tree carbon at age 20;
  - 74.9 t CO2e per acre at age 40 (62.8 to 85.5 across site index 70 to 87).
- Applied to the 21,602 high-priority acres in blocks, that is about 1.6 million t CO2e at year 40. This is before any baseline or buffer deduction.

## Method

- **Eligibility.** USDA Cropland Data Layer 2012 to 2021 and Impact Observatory 2023 land cover, both from Microsoft Planetary Computer. Everything is resampled to a 30 m grid in EPSG:5070.
- **Priority.** The score is the equal-weight average of four factors, each 0 to 1:
  - hydric soil percent, summed from gNATSGO components;
  - dominant flooding frequency;
  - how low the field ranks on the crop productivity index (NCCPI);
  - distance to forest.

  The gNATSGO tables are queried with DuckDB SQL straight from the published Parquet files. A sensitivity table recomputes the high class with each factor left out.
- **Growth.** FVS Southern variant (release 2027.1.1), run through `fvs2py` and `fvs-runtime`. Bare-ground planting uses ESTAB/PLANT keywords, and the Fire and Fuels Extension reports carbon. Site index is the 25th, 50th and 75th percentile of FIA `SICOND` on Delta oak/gum/cypress conditions.

## Run it

```
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace reforestation_suitability.ipynb
```

Everything it needs is public and needs no login. The notebook downloads its inputs to `data/raw/`, which git ignores.

## Data sources

- USDA NASS Cropland Data Layer: `usda-cdl` on Planetary Computer.
- Impact Observatory / Esri annual land cover: `io-lulc-annual-v02`.
- USDA NRCS gNATSGO: rasters and Parquet tables on Planetary Computer.
- USFS FIA DataMart: Arkansas COND, PLOT and FVS_STANDINIT_COND tables.
- U.S. Census Bureau cartographic boundary files, 2023.
