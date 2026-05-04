# Data Dictionary and Source Notes

This file documents the datasets currently used in this repository. If a source URL is uncertain, it is intentionally marked as TODO.

## 1) `data/undernourishment_raw.csv`
- **Purpose:** Country-level undernourishment rates by year; used to derive `latest_undernourishment`.
- **Likely source family:** World Bank/FAO food security indicators export format (based on `YR####` columns).
- **Known key columns:**
  - `economy`: economy code (appears like ISO-style code)
  - `Country`: country name used as merge key
  - `YR2019` ... `YR2023`: annual undernourishment values (%)
- **How used:** Notebook backfills across `YR*` columns to create one recent value per country.
- **Limitations:** Year coverage may vary by country; missing values are present.
- **Source URL:** TODO (confirm exact portal/export link).

## 2) `data/major_ports.csv`
- **Purpose:** Coordinates of major international ports.
- **Known key columns:**
  - `name`: port name
  - `lat`: latitude
  - `lon`: longitude
- **How used:** Computes each country's nearest-port geodesic distance.
- **Limitations:** Port selection criteria are undocumented; may omit important regional ports.
- **Source URL:** TODO (confirm exact source and inclusion criteria).

## 3) `data/country_centroids.csv`
- **Purpose:** Country centroid coordinates for distance calculations and mapping.
- **Known key columns:**
  - `country`: country code
  - `latitude`, `longitude`: centroid coordinates
  - `name`: country name used for joins
- **How used:** Joined to undernourishment data to enable nearest-port distance calculation.
- **Limitations:** Centroids may not represent population/trade centers; name-based join can drop mismatched countries.
- **Source URL:** TODO (confirm exact source).

## 4) `data/WEO_Data.xls`
- **Purpose:** IMF-style World Economic Outlook dataset used to extract GDP.
- **Important note:** File extension is `.xls`, but content is tab-delimited text in current workflow.
- **Known key columns:**
  - `Country`
  - `Subject Descriptor`
  - `Units`
  - `Scale`
  - yearly columns including `2024`
- **How used:** Filtered to `Gross domestic product, current prices` with `U.S. dollars` and `Billions`, then merged on `Country`.
- **Limitations:** Country coverage and data year availability vary; using only one GDP year reduces temporal depth.
- **Source URL:** TODO (confirm exact IMF download URL/version date).

## 5) `data/processed_food_security_analysis.csv`
- **Purpose:** Processed output snapshot containing merged country features and derived nearest-port distance.
- **Known key columns:**
  - `Country`, `latest_undernourishment`, `latitude`, `longitude`, `dist_to_nearest_port_km`
- **How used:** Serves as saved intermediate/output for downstream analysis.
- **Limitations:** Depends on previous join assumptions and missingness decisions.

---

## Cross-dataset merge caveats
- Merges are currently name-based (`Country` ↔ `name`), which can fail for alternate spellings and political naming differences.
- Recommended improvement: add an explicit country-key harmonization table (e.g., ISO3) and report unmatched rows.
