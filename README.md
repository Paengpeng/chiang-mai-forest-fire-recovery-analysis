# chiang-mai-forest-fire-recovery-analysis
Forest fire analysis and recovery prioritization in Chiang Mai using satellite data and Google Earth Engine.
# Chiang Mai Forest Fire Analysis & Recovery Prioritization

## Overview
This project analyzes forest fire patterns and vegetation recovery in Chiang Mai, Thailand, using satellite imagery and Google Earth Engine. It focuses on identifying burned areas, assessing fire severity, monitoring fire recurrence, and prioritizing areas for forest recovery.

## Objectives
- Analyze forest fire patterns from 2023 to 2026.
- Identify burned areas and assess fire severity.
- Monitor recurring fire locations.
- Examine vegetation recovery in burned areas.
- Develop a priority recovery map to identify areas that may require restoration.

## Tools & Technologies
- Python
- Google Earth Engine (GEE)
- Google Colab
- geemap
- Pandas
- Matplotlib
- Sentinel-2 Satellite Imagery
- NASADEM
- FIRMS Fire Data

## Methodology

### 1. Data Collection
- Retrieve Sentinel-2 satellite imagery.
- Collect fire hotspot data from FIRMS.
- Obtain elevation data from NASADEM.

### 2. Data Processing
- Filter satellite imagery by date and cloud coverage.
- Define Chiang Mai's geographical boundary.
- Process satellite images using Google Earth Engine.

### 3. Vegetation and Fire Analysis
- Calculate NDVI to examine vegetation conditions.
- Calculate NBR and dNBR to assess changes in burned areas and fire severity.
- Analyze fire recurrence from 2023 to 2026.

### 4. Spatial Analysis
- Estimate burned areas by year and district.
- Identify locations with recurring fire incidents.
- Examine early vegetation recovery using NDVI.

### 5. Recovery Prioritization
- Combine fire severity, fire recurrence, and vegetation recovery indicators.
- Generate a priority recovery map to identify areas that may need attention.

## Results
- Burned area statistics by year and district.
- Fire severity and recurrence maps.
- Vegetation recovery analysis.
- Forest recovery priority map.

## Project Files
- `notebooks/`: Google Colab notebook containing the analysis.
- `visualizations/`: Maps and charts generated from the analysis.

## Data Sources
- Sentinel-2: Copernicus / Google Earth Engine
- FIRMS: NASA Fire Information for Resource Management System
- NASADEM: NASA Digital Elevation Model
- FAO GAUL: Administrative boundaries
