# Methodology

## Objective

The project explored the spatial distribution of cyclist collisions involving killed or seriously injured (KSI) road users in Toronto and compared those concentrations with the city's cycling infrastructure.

## Data Preparation

Two public geospatial datasets were used:

1. **Traffic collision data** containing geocoded cyclist-involved collision records.
2. **Cycling network data** containing line features for cycling facilities such as bike lanes, cycle tracks, multi-use trails, and other route types.

For the original ArcGIS Online workflow:

- Collision data was exported as **CSV**.
- Cycling-network data was exported as **GeoJSON**.
- Both datasets were maintained in **WGS 84** for web mapping.
- Records without usable coordinates were excluded from the collision visualization.

## Visualization

### Collision Density

The collision point layer was represented using a heat map. The visualization emphasized locations where multiple cyclist KSI incidents occurred near one another, allowing broad spatial concentrations to emerge instead of focusing only on individual points.

The heat-map radius / area of influence and edge softness were adjusted to make clustering interpretable at the selected map scale.

### Cycling Infrastructure

The cycling-network layer was symbolized by infrastructure category so different facility types could be distinguished. Transparency was applied so the underlying collision-density surface remained visible.

### Basemap and Layout

A light basemap was selected to reduce visual competition with the thematic layers. Titles, legend information, scale information, and map context were retained in the exported outputs.

## Interpretation

The resulting maps show substantial concentrations of cyclist KSI collisions in central Toronto, including major downtown corridors and areas near the waterfront. The infrastructure overlay provides a visual basis for identifying locations where further safety analysis may be useful.

The analysis is intentionally exploratory. It does not calculate collision risk per cyclist, test statistical association, or infer causal effects of cycling infrastructure.

## Limitations

### Severity Coverage

KSI records represent only the most serious collisions. Minor collisions, near misses, and unreported events are not captured.

### Missing Coordinates

Records with unusable coordinates cannot be mapped accurately and were excluded, potentially reducing the number of represented incidents.

### Temporal Mismatch

A major limitation is the mismatch between historical collision events and the cycling network shown at the time the project was completed. A facility visible in the network layer may not have existed when an older collision occurred.

### Exposure

The map does not normalize collisions by cyclist volume, motor-vehicle volume, road length, or time spent cycling. High collision counts may partly reflect high levels of cycling activity.

### Causation

Spatial proximity is not evidence that cycling infrastructure caused a collision. Infrastructure may also be installed in locations that already have high cycling demand or historical safety concerns.

## Potential Extensions

A stronger follow-up analysis could add:

- historical cycling-network snapshots;
- cyclist-volume or Bike Share trip data as an exposure measure;
- intersection and road geometry;
- speed limits and traffic volumes;
- collision severity and temporal trends;
- spatial joins / buffers around infrastructure;
- normalized collision rates;
- statistical hotspot analysis.
