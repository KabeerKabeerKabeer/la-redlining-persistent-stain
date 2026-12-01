# The Persistent Stain: Quantifying the Legacy of 1930s Redlining in Modern Los Angeles (& Global Parallels in Karachi)

**Spatial Data Science & Urban Disparity Study** · *Kabeer Ali (FAST-NUCES Islamabad)*

## Overview
Do the residential security lines drawn by the federal Home Owners' Loan Corporation (HOLC) in the 1930s still govern environmental exposure, economic opportunity, and infrastructure access nearly a century later?

This repository joins **417 historical 1930s Los Angeles HOLC polygons** (*Mapping Inequality*) onto **2,498 modern 2020 Los Angeles County census tracts** across **13 socioeconomic, environmental, public-health, and infrastructure datasets**, and compares the structural mechanism of spatial exclusion with **Planned Areas vs. Unplanned *Katchi Abadis* in Karachi, Pakistan** (*World Bank Karachi City Diagnostic, 2018*).

---

## Spatial Engineering Pipeline
1. **Coordinate Reference & Spatial Join (`EPSG:3310` California Albers):**
   - Historical 1930s Los Angeles HOLC neighborhood polygons (`417` zones graded `A` *"Best"*, `B` *"Still Desirable"*, `C` *"Definitely Declining"*, `D` *"Hazardous"*) reprojected to equal-area `EPSG:3310` and spatially joined against `2,498` 2020 US Census TIGER/Line tracts (`50` Grade A, `166` Grade B, `578` Grade C, `288` Grade D, `1,416` ungraded).
2. **Temporal Tract Crosswalk (`2010 → 2020`):**
   - Built a `2,346`-row Los Angeles County Census tract crosswalk (`COUNTY_2010 == '037'`) to harmonize 2010-vintage federal datasets (USDA Food Deserts, ACS socioeconomic series) with 2020-vintage CalEnviroScreen 4.0 pollution & toxic-release records without tract-split leakage.
3. **13 Merged Datasets:**
   - Mapping Inequality 1930s HOLC Polygons (`mappinginequality.json`)
   - CalEnviroScreen Pollution Burden & Toxic Releases
   - Below Federal Poverty Line (`below_fpl_pct`, `below_200fpl_pct`)
   - Tract-Level Unemployment & High School Graduation Rates
   - Household Broadband Internet & Computer Access Gaps
   - USDA Food Access Research Atlas (`LILATracts_1And10`, `LATracts_half`) & Child Food Insecurity
   - Tree Canopy Coverage, Schools/Colleges & LAPD Crime Incidence (`2020–Present`)

---

## Key Empirical Findings (Los Angeles HOLC Tracts)

| 1930s HOLC Grade | Modern Tracts | Mean Below-FPL Poverty | CalEnviroScreen Pollution Score | Mean Unemployment | High School Grad+ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Grade A ("Best")** | `50` | **7.38%** | **5.70** | **3.62%** | **95.32%** |
| **Grade B ("Still Desirable")** | `166` | **11.31%** | **6.24** | **5.05%** | **85.39%** |
| **Grade C ("Definitely Declining")** | `578` | **17.34%** | **6.41** | **4.93%** | **74.69%** |
| **Grade D ("Hazardous" / Redlined)** | `288` | **19.46%** (`2.64×` Grade A) | **6.87** | **5.40%** | **68.00%** |

- **The Economic Cascade (Sankey Analysis):** Historical Grade `A` tracts flow overwhelmingly into modern low-unemployment and low-poverty strata, whereas Grade `C` and `D` tracts feed disproportionately into medium/high unemployment and persistent poverty.
- **The Global Parallel — Karachi, Pakistan (*World Bank Diagnostic, 2018*):** Comparing formal Planned Areas against informal *Katchi Abadis* reveals the same spatial feedback loop of municipal disinvestment:
  - **Piped Water:** `92%` vs. `44%`
  - **Sewerage Connection:** `85%` vs. `12%`
  - **Solid Waste Collection:** `60%` vs. `15%`
  - **Open Parks / Green Space:** `22%` vs. `3%`
  - **Regularized Secure Tenure:** `100%` vs. `25%`

---

## Repository Contents
- `LA_Redlining_Persistent_Stain.ipynb` — Full end-to-end spatial join, crosswalk harmonization, raincloud distributions, correlation matrix, interactive SPLOM, Economic Cascade Sankey, 5-axis Inequality Radar, and Karachi World Bank parallel.
- `requirements.txt` — Python geospatial & visualization dependencies (`geopandas`, `folium`, `plotly`, `seaborn`, `scikit-learn`, `ptitprince`).
