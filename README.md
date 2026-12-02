# Remote Sensing & GIS Cartographic Portfolio

![Portfolio Banner](assets/portfolio-images/portfolio_banner.png)



---

## Overview

Welcome to my **Remote Sensing & Geographic Information Systems (GIS) Portfolio**. This repository is structured specifically around **high-resolution static PNG map exports** produced in **ArcGIS Pro** and **ARCMAP**.



---

## Featured Project Categories
## Featured Project Categories

This portfolio is organized into **8 specialized project directories**, encompassing **123 thematic maps**, **15 statistical climate/crop charts**, and dedicated technical documentation (`README.md`) inside every folder.

### Portfolio Overview

| # | Project Category | Focus & Methodology | Deliverables | Documentation |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **[Environmental Heritage Assessment](./Environmental_Heritage_Assessment/)** | Multi-temporal (2002–2024) UNESCO buffer encroachment, deforestation, NDVI, LST, NDBI, MNDWI, rainfall, ecotourism exposure & composite threat modeling | 26 Maps | [View README](./Environmental_Heritage_Assessment/README.md) |
| **2** | **[Flood Risk Assessment](./Flood_Risk_Assessment/)** | Analytic Hierarchy Process (AHP) multi-criteria flood susceptibility, risk, and inundation modeling across 10 hydrological & terrain factors | 14 Maps | [View README](./Flood_Risk_Assessment/README.md) |
| **3** | **[Okomu Poaching Hotspots](./Okomu_Poaching_Hotspots/)** | Getis-Ord $G_i^*$ spatial hotspot clustering, ranger patrol accessibility surfaces, LULC (2023), and pre-/post-incident spectral disturbance (NDVI, SAVI, NDBI, NDTI) | 12 Maps | [View README](./Okomu_Poaching_Hotspots/README.md) |
| **4** | **[Soil Erosion Assessment](./Soil_Erosion_Assessment/)** | Quantitative soil loss estimation using the Revised Universal Soil Loss Equation (RUSLE: $R$, $K$, $LS$, and $C$ factors) | 12 Maps | [View README](./Soil_Erosion_Assessment/README.md) |
| **5** | **[Climate Change & Cassava Production](./climate_change_cassava_production/)** | Agro-climatic anomaly analysis (rainfall, $T_{\min}$/$T_{\max}$, solar radiation, humidity, wind speed) paired with decadal NDVI, EVI, LST (2014–2024) & cultivated area trends | 8 Maps, 8 Charts | [View README](./climate_change_cassava_production/README.md) |
| **6** | **[Climate Change, Public Perception & Oil Palm Production](./climate_change_public_perception_oil_palm_production/)** | Integrated climate anomaly tracking and decadal Earth observation change detection (NDVI, EVI, LST, NDWI, rainfall & LULC 2014–2024) | 14 Maps, 7 Charts | [View README](./climate_change_public_perception_oil_palm_production/README.md) |
| **7** | **[Multi-Resolution Model Forecast Verification](./verification_multi_resolution_model_forecasts/)** | Spatiotemporal validation of monthly 2024 forecast precipitation against historical benchmark rainfall records (January–December 2024) & NDVI baseline | 26 Maps | [View README](./verification_multi_resolution_model_forecasts/README.md) |
| **8** | **[Other Geospatial Maps](./Other_Geospatial_Maps/)** | Standalone cartographic collection spanning supervised LULC, regional study areas (Oyo, Ondo, Ekiti), DEM/slope terrain models & vegetation/water indices | 11 Maps | [View README](./Other_Geospatial_Maps/README.md) |

---

### Detailed Category Breakdown

#### 1. Environmental & Protected Area Monitoring
* **[Environmental Heritage & Ecotourism Risk Assessment](./Environmental_Heritage_Assessment/)**
  Evaluates two decades (2002, 2014, 2024) of land-cover change, forest loss, thermal anomalies (LST), built-up encroachment (NDBI), surface wetness (MNDWI), and precipitation dynamics around heritage and ecotourism zones, culminating in a **UNESCO Composite Threat Index** and **Environmental Risk Index**.
* **[Okomu National Park Poaching Hotspots](./Okomu_Poaching_Hotspots/)**
  Combines **Getis-Ord $G_i^*$ hotspot analysis** and **patrol accessibility modeling** with pre- and post-incident vegetation, soil-adjusted, built-up, and tillage indices (NDVI, SAVI, NDBI, NDTI) to support anti-poaching surveillance and protected-area management.

#### 2. Hydrological & Land Degradation Hazard Modeling
* **[Flood Susceptibility, Risk & Inundation Modeling (AHP)](./Flood_Risk_Assessment/)**
  Integrates DEM elevation, slope, Topographic Wetness Index (TWI), drainage density, river/road proximity, Hydrologic Soil Groups (HSG), rainfall, LULC, and NDVI within an **AHP decision framework** to delineate flood susceptibility, vulnerability risk, and inundation extents.
* **[RUSLE Soil Erosion & Sediment Loss Modeling](./Soil_Erosion_Assessment/)**
  Derives spatial rainfall erosivity ($R$), soil erodibility ($K$), topographic slope-length/steepness ($LS$), and cover-management ($C$) layers to quantify and classify soil erosion severity.

#### 3. Agro-Climatology & Meteorological Forecast Verification
* **[Climate Change & Cassava Production Dynamics (2014–2024)](./climate_change_cassava_production/)**
  Links multi-year meteorological trends (rainfall anomalies, temperature extremes, solar radiation, relative humidity, and wind speed) with satellite-derived crop vigor (NDVI, EVI), thermal stress (LST), and cassava cultivated area records.
* **[Climate Variability, Public Perception & Oil Palm Production (2014–2024)](./climate_change_public_perception_oil_palm_production/)**
  Examines climate variability and stakeholder perceptions alongside decadal shifts in vegetation health (NDVI, EVI), surface moisture (NDWI), land surface temperature (LST), rainfall distribution, and land-use transitions.
* **[Verification of Multi-Resolution Model Forecasts (2024)](./verification_multi_resolution_model_forecasts/)**
  Compares monthly historical rainfall observations against multi-resolution model precipitation forecasts across all 12 months of 2024 to assess spatial and seasonal forecast skill.

#### 4. Core Cartographic & Thematic Reference Maps
* **[Other Geospatial Maps](./Other_Geospatial_Maps/)**
  Curated cartographic outputs organized into four sub-collections:
  * **Land Use / Land Cover (`LULC_Maps/`):** Supervised LULC classifications (2 maps)
  * **Study Area Maps (`Study_Area_Maps/`):** Administrative and regional boundary maps covering Oyo, Ondo, and Ekiti States (5 maps)
  * **Terrain Maps (`Terrain_Maps/`):** Digital Elevation Model (DEM) and terrain slope surfaces (2 maps)
  * **Vegetation & Water Maps (`Vegetation_Maps/`):** NDVI vegetation vigor and NDWI surface water index maps (2 maps)
| # | Project Category | Focus & Techniques | Folder Link |
|---|---|---|---|
| **01** | **Environmental Threats to UNESCO Heritage Sites (SW Nigeria)** | Multi-criteria spatial overlay, buffer encroachment analysis, LULC change detection | [View Project](./Environmental_Heritage_Assessment/README.md) |
| **02** | **Poaching Hotspots in Okomu National Park, Nigeria** | Getis-Ord Gi* spatial clustering, Kernel Density Estimation, least-cost patrol modelling | [View Project](./Okomu_Poaching_Hotspots/README.md) |
| **04** | **Flood Risk Assessment** | Analytical Hierarchy Process (AHP), Topographic Wetness Index (TWI), hydrological modelling | [View Project](./Flood_Risk_Assessment/README.md) |
| **05** | **Soil Erosion Assessment** | Revised Universal Soil Loss Equation (RUSLE), R, K, LS, C, and P factor raster modelling | [View Project](./Soil_Erosion_Assessment/README.md) |
| **06** | **Other Geospatial & Remote Sensing Maps** | Study area maps, Random Forest LULC, SRTM DEM, Slope, NDVI, and NDWI outputs | [View Gallery](./Other_Geospatial_Maps/README.md) |

---

## Cartographic Previews

### 01. UNESCO Heritage Environmental Threat Index
![UNESCO Threat](Environmental_Heritage_Assessment/maps/01_unesco_composite_threat_index.png)

### 02. Lower Ogun Osun soil Erosion Analysis
![Okomu Hotspot](Soil_Erosion_Assessment/maps/01_rusle_soil_loss_erosion_map.png)

### 04. Multi-Criteria Flood Susceptibility Zonation 
![Flood Risk](Flood_Risk_Assessment/maps/01_flood_susceptibility_ahp_map.png)

---



---

## Author & Contact

- **Name:** Paul Oluwasegun Adebisi
- **Qualification:** B. Tech Remote Sensing & Geoscience Information Systems
- **Core Tools:** ArcGIS Pro, QGIS, Google Earth Engine (GEE), ENVI
- **GitHub:** `https://github.com/oluwasegunopaul-hub`
- **Email:** `pauloadebisi@yahoo.com`
