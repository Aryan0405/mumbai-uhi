# Mumbai Urban Heat Hazard and Exposure Map

An interactive mapping project examining land surface heat patterns and population exposure across Greater Mumbai (BMC) using a 500 m grid.

**This project maps heat hazard and population exposure, not social vulnerability.** It does not incorporate socioeconomic or health-related indicators. The land cover component (S) is derived entirely from satellite-based vegetation and built-up indices.

## Project Overview

The project provides four interactive views:

- **Zone Map:** Identifies the top 180 cells (approximately 10% of the 1,794 core cells) based on the combined heat index. Of these, 107 cells are classified as robust hotspots, appearing under all five exposure-weight configurations tested, while 73 are classified as fragile hotspots, appearing under only some configurations.
- **Index Map:** Displays the continuous heat index, with an option to switch between the primary index and an alternative version without population exposure.
- **Monthly Comparison:** Shows whether each hotspot cell appears in the March composite, April–May composite, both, or neither.
- **Cell Details:** Provides the stored attributes and calculated values for individual grid cells.

## Data Sources and Processing

| Layer | Source | Notes |
|---|---|---|
| Land Surface Temperature (LST) | Landsat 8/9, March–May 2024–2026 | 24 effective observation dates, with greater representation from March |
| NDVI and NDBI | Landsat 8/9 | Used to derive the land cover component |
| Population | WorldPop 2020 | Approximately 5% higher than the MCGM 2023 figure |
| Administrative Boundary | BMC ward boundary file | Approximately 10 years old |

The analysis uses an 84 × 48 grid with a 500 m cell size in EPSG:32643. Of the 4,032 grid cells, 2,005 intersect the BMC boundary. After applying the analysis criteria, 1,794 cells are retained as the core study area.

The application uses geographic coordinates (CRS84) for map rendering.

## Methodology

Three standardised components are used to construct the heat index:

- **H (Heat):** Standardised land surface temperature.
- **S (Land Cover):** Standardised combination of negative NDVI and positive NDBI, representing vegetation and built-up characteristics.
- **E (Exposure):** Standardised population density calculated over land areas.

The primary index is calculated as:

\[
I = 0.4H + 0.4S + 0.2E
\]

An alternative index excluding population exposure is also calculated:

\[
I_{no-exposure} = 0.5H + 0.5S
\]

The hotspot zone consists of the 180 cells with the highest primary index values.

The 20% exposure weight is an analytical assumption selected for this study rather than a statistically estimated parameter. To examine its influence, five different exposure-weight configurations are compared.

## Key Findings

**1. Hotspot identification is sensitive to exposure weighting.**

Of the 180 cells identified in the primary hotspot zone, 107 remain classified as hotspots across all five weighting configurations. The remaining 73 are sensitive to the selected weights.

The overlap between the zones produced by the no-exposure and 50% exposure configurations is relatively low, with a Jaccard similarity of 0.423.

**2. Heat and land cover components are strongly correlated.**

The correlation between H and S is 0.825, indicating that the two components capture substantially overlapping patterns. Consequently, the combined index largely represents a common heat and built-up intensity gradient.

**3. Monthly comparisons show substantial spatial consistency.**

March land surface temperatures are approximately 2.14°C lower than the April–May composite.

When S and E are held constant at their all-date values, the March and April–May hotspot zones have a Jaccard similarity of 0.80. Additionally, 106 of the 107 weight-robust cells appear in both monthly zones.

This comparison evaluates the sensitivity of the heat component to the selected observation periods. It does not establish monthly stability for S or E, or represent seasonal patterns outside March–May.

**4. Clustering reflects a continuous spatial gradient.**

K-Means clustering is used to examine spatial patterns in the index. The resulting groups divide a continuous gradient into segments and should not be interpreted as naturally occurring or independently established hazard categories.

## Limitations and Considerations

- **Surface temperature:** Landsat-derived LST represents land surface temperature, not near-surface air temperature or the temperature experienced by individuals.
- **Observation coverage:** The analysis is based on a limited number of clear-sky observations, with greater representation from March.
- **Spatial resolution:** Landsat thermal measurements have a native resolution of 100 m, while the analysis is conducted on a 500 m grid.
- **Hotspot threshold:** The top 10% threshold is an analytical choice and does not represent a naturally defined boundary between hotspot and non-hotspot areas.
- **Weight selection:** The index weights are assumptions. Different configurations can produce different hotspot boundaries.
- **Observation availability:** Cells classified as `thin_obs` have fewer clear-sky observations. These cells are concentrated in an eastern band but are not overrepresented in the hotspot zone (8 of 180 cells).
- **Displayed precision:** The application displays rounded values. Hotspot classifications are calculated using full-precision values and are not recalculated from rounded figures.
- **Geographical validation:** Checks against a park area and the coastline produced consistent results. However, the approximate park boundary coordinates have not been independently verified.
- **Application testing:** The 62 automated tests cover data pipeline utilities. The Streamlit application itself has been checked manually and does not currently have automated UI tests.
- **Log files:** Most pipeline logs are excluded from version control; 15 log files remain tracked. These logs should not be treated as a complete record of the analysis.
- **Monthly data provenance:** `src/month_index_r2.py` was modified after generating `cells_index_month.csv`. The provenance of this output therefore relies on the independent recomputation implemented in `src/verify_month_csv_r3.py`.
- **Administrative boundary:** The BMC boundary used in this project covers 458.1 km², approximately 5% below the 483.14 km² figure published by MCGM. The discrepancy has not been investigated.
- **Monthly comparison records:** The Jaccard similarity of 0.80 and the count of 106 out of 107 robust cells are reported in `logs/phase7b_month_index.txt` and `logs/phase7c_verify_r3.txt`, which are not included in the repository. A Jaccard value of 0.644 reported in STATUS.md refers to the LST-only comparison, not the full index.

## Data Sources and Licensing

- **Landsat 8/9:** Satellite imagery provided by the United States Geological Survey (USGS). Landsat data are in the public domain.
- **Population:** WorldPop, School of Geography and Environmental Science, University of Southampton ([worldpop.org](https://www.worldpop.org/)). Data are licensed under CC BY 4.0. Reference: Bondarenko, Kerr, Sorichetta and Tatem (2020), India constrained 100 m dataset, DOI: [10.5258/SOTON/WP00684](https://doi.org/10.5258/SOTON/WP00684). Population values in this repository are aggregated to the 500 m analysis grid and constitute a derived dataset.
- **Basemap:** OpenStreetMap contributors and CARTO.
- **Administrative boundary:** BMC ward polygons, identified through the [DataMeet Municipal Spatial Data collection](https://projects.datameet.org/Municipal_Spatial_Data/). The original boundary file is not included in this repository. Licensing information for the collection varies across sources, so its terms should be verified before reuse.

No open-source licence has currently been assigned to the project code or derived datasets. Standard copyright restrictions therefore apply.

## Installation and Usage

### Environment Setup

```bash
conda env create -f env/environment.yml
conda activate uhi
pip install -r requirements.txt
```

### Run the Application

```bash
streamlit run app.py
```

The application loads `data/app/cells_app_r2.geojson`, which contains approximately 1.4 MB of data, 1,794 features and 30 properties per feature.

Basemap tiles are retrieved from the internet.

### Running Tests

```bash
python -m pytest tests -q
```

The pipeline scripts and processing utilities are located in `src/`.
