# CycleSafeTO

**Exploratory spatial analysis of cyclist collisions and cycling infrastructure in Toronto using ArcGIS Online and open municipal data.**

![Cyclist collisions and cycling network in Toronto](images/cycling-network-overlay.png)

## Overview

CycleSafeTO examines where cyclist collisions involving killed or seriously injured (KSI) road users are concentrated in Toronto and how those patterns overlap with the city's cycling network.

The project combines cyclist collision point data with cycling infrastructure line data in ArcGIS Online. Collision locations were visualized as a density heat map and compared with bike lanes, cycle tracks, multi-use trails, and other cycling facilities.

> **Research question:** Where are the most frequent bicycle collisions in Toronto, and how do those collision concentrations relate spatially to designated cycling infrastructure?

This is an **exploratory spatial analysis**. The maps identify geographic patterns and areas for further investigation; they do not establish that cycling infrastructure causes or prevents collisions.

## Project Outputs

### Cyclist Collision Density

![Cyclist collision density in Toronto](images/cyclist-collision-density.png)

A heat-map visualization was used to identify concentrations of cyclist KSI collisions. Higher-density areas are concentrated in central Toronto, with visible clustering along major downtown corridors.

### Collision Density + Cycling Network

![Cyclist collision density with cycling infrastructure](images/cycling-network-overlay.png)

The cycling network was overlaid on the collision-density surface to compare collision concentrations with the spatial distribution of cycling facilities.

## Workflow

1. Obtained cyclist collision and cycling-network data from public Toronto data sources.
2. Exported collision records to CSV and cycling-network features to GeoJSON.
3. Retained WGS 84 geographic coordinates for compatibility in ArcGIS Online.
4. Uploaded both datasets as hosted feature layers.
5. Filtered collision records to cyclist-involved incidents with valid coordinates.
6. Created a heat map to visualize collision density.
7. Symbolized cycling infrastructure by facility type.
8. Adjusted transparency to allow simultaneous interpretation of the heat map and line network.
9. Exported map views for analysis and communication.

See [docs/methodology.md](docs/methodology.md) for additional detail.

## Tools & Technologies

- **ArcGIS Online**
- **Hosted feature layers**
- **CSV** point data
- **GeoJSON** line data
- **WGS 84** geographic coordinate system
- Heat-map / density visualization
- Attribute filtering and thematic symbology
- Open municipal geospatial data

## Key Findings

- Collision concentrations were strongest in central Toronto rather than being evenly distributed across the city.
- Several major downtown and waterfront corridors showed visible concentrations of cyclist KSI incidents.
- Overlaying collision density with the cycling network helps identify areas where safety conditions and infrastructure history warrant deeper investigation.

These findings are descriptive and should be interpreted alongside the project limitations below.

## Limitations

- The collision dataset focuses on **killed or seriously injured (KSI)** road users, so minor and unreported collisions are not represented.
- Records with missing or invalid coordinates were excluded from the spatial visualization.
- The cycling-network layer represents the network available when the project was completed and does not reconstruct the network as it existed at the date of every collision.
- A visual overlap between collisions and cycling infrastructure does **not** establish causation.
- Exposure variables such as cyclist volumes, traffic volumes, intersection design, speed limits, and infrastructure age were not modeled.
- The maps represent a project snapshot completed in **November 2025**; source datasets may have been updated since then.

## Data Sources

The original analysis used public data from the City of Toronto / Toronto Police Service ecosystem. Raw third-party datasets are not redistributed in this repository; instead, the current public source pages are documented in [data/README.md](data/README.md).

- **Traffic Collisions** — Toronto Police Service / City of Toronto Open Data
- **Cycling Network** — City of Toronto Transportation Services / Open Data

## Repository Structure

```text
CycleSafeTO/
├── README.md
├── .gitignore
├── images/
│   ├── cyclist-collision-density.png
│   └── cycling-network-overlay.png
├── docs/
│   └── methodology.md
└── data/
    └── README.md
```

## Reproducing the Analysis

Because the original work was created in ArcGIS Online and the submitted course archive did not include an exportable ArcGIS project package or the raw source datasets, this repository preserves the analysis outputs and documents the workflow rather than packaging a local project file.

To reproduce the analysis:

1. Download the current versions of the collision and cycling-network datasets from the sources in `data/README.md`.
2. Import the datasets into ArcGIS Online.
3. Filter the collision layer to relevant cyclist records with valid coordinates.
4. Create a density/heat-map visualization for collision locations.
5. Style the cycling-network layer by infrastructure type.
6. Overlay the layers and adjust transparency for comparison.

## Skills Demonstrated

`ArcGIS Online` · `GIS` · `Spatial Analysis` · `Open Data` · `Heat Mapping` · `Vector Data` · `Cartography` · `Transportation GIS` · `Data Quality` · `Spatial Communication`

## Academic Context

This project originated from coursework in **GEOG 187: Geospatial Data Science** and has been reorganized here.

## Academic Integrity

This repository contains university coursework shared for portfolio review and educational reference only. Copying, redistributing, or submitting this work as coursework is not permitted.

See [ACADEMIC_INTEGRITY.md](ACADEMIC_INTEGRITY.md) for details.
