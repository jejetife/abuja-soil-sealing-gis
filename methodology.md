# Methodology - Abuja Soil Sealing & Flood Risk (2015-2025)

## 1. Study Area
Abuja, Federal Capital Territory (FCT), Nigeria. A rapidly urbanising city where expansion is increasing sealed surfaces.

## 2. Objective
- Map soil sealing from 2015 to 2025
- Quantify sealing rates and spatial patterns
- Model hydrological impact at sub-catchment scale
- Identify areas with highest increase in runoff / flood risk

## 3. Data Sources
- Multi-temporal satellite imagery (2015-2025)
- Open geospatial datasets for Abuja FCT boundaries, drainage, and topography
- Rainfall data for runoff estimation

## 4. Workflow

### Step 1: Data Pre-processing
- Cloud masking and image compositing
- Projection to a common CRS for Abuja FCT
- Clipping to study area boundary

### Step 2: Land Cover Classification
- Classify sealed surfaces (buildings, roads, concrete) vs unsealed surfaces (vegetation, bare soil, water)
- Accuracy assessment using validation points

### Step 3: Change Detection
- Compare sealed area for 2015, 2020, and 2025
- Calculate sealing rate (ha/year) and percentage change per district / sub-catchment

### Step 4: Hydrological Modelling
- Delineate sub-catchments
- Estimate runoff using land cover, soil, slope, and rainfall
- Compare runoff before and after sealing

### Step 5: Risk Mapping
- Rank sub-catchments by increase in runoff
- Produce flood-risk hotspot map for planning

## 5. Tools
QGIS / ArcGIS, Google Earth Engine, Python (geopandas, rasterio), and open satellite data.

## 6. Expected Outputs
- Multi-temporal soil sealing maps (2015-2025)
- Sealing rate tables and charts
- Sub-catchment runoff change map
- Flood-risk hotspot map for FCDA and FCT Water Board

## 7. Relevance
Supports Sendai Framework, New Urban Agenda, and SDG 6 & 11 for risk-based land use planning.

## 8. Future Work
- Extend to gully erosion mapping in Abuja FCT
- Publish sample code and notebooks
- Add validation dataset
