# Nyika National Park and Vwaza Marsh Wildlife Reserve: AlphaEarth Foundations change baseline, 2017-2025

Annual change-intensity screening of Nyika National Park and Vwaza Marsh Wildlife Reserve (Malawi) from the Google DeepMind AlphaEarth Foundations Satellite Embedding V1 dataset (64-D annual embeddings, 10 m pixels, 2017-2025).

The AlphaEarth Foundations Satellite Embedding dataset is produced by Google and Google DeepMind.
Licence: CC-BY 4.0.

![Nyika National Park and Vwaza Marsh: where the land changed most, 2017 to 2025](maps/nyika_vwaza_alphaearth_change_2017_2025.svg)

Close-ups of the biggest places: [maps/nyika_vwaza_alphaearth_hotspot_zooms.svg](maps/nyika_vwaza_alphaearth_hotspot_zooms.svg)

## What you are looking at (in plain English)

**What the maps show.** Satellites photograph Nyika National Park and Vwaza Marsh Wildlife Reserve every year. Google DeepMind's AlphaEarth system turns each year's pictures into a kind of "fingerprint" for every 10 m x 10 m square of land (about the size of a small house plot). We compared the 2017 fingerprint with the 2025 fingerprint, square by square, and coloured the map by how different they are.

- **Soft green:** the land looks much the same as in 2017.
- **Yellow, orange and bright red:** the land looks very different from 2017. Orange and bright red are the biggest changes.
- **Numbered black-and-white circles (N1 to N10 for Nyika, V1 to V10 for Vwaza):** the ten biggest clusters of change in each park, with 1 the largest. Use the tables on the map (or the links below) for their GPS points.
- **Sand colour:** land outside the parks, not analysed. The dashed line is the Malawi-Zambia border (approximate), with MALAWI and ZAMBIA written on each side. A small "Where in Malawi?" map in the corner shows where the parks sit in the country.
- **Numbers on the edges of the maps:** decimal latitude and longitude (for example -10.33 and 33.94), the same format Google Maps and phone navigation apps use.

**What is a "hotspot cluster"?** It is a patch of neighbouring squares that all changed a lot (in the top 1% of that park). We found 39 clusters in Nyika (2,471.97 hectares in total) and 19 in Vwaza Marsh (167.95 hectares). One hectare is a square of 100 m x 100 m, about 1.4 football pitches. Most of both parks changed little. The biggest Nyika cluster (N1) is 853.2 hectares (about 1,200 football pitches) at -10.333992, 33.945386 ([open in Google Maps](https://www.google.com/maps?q=-10.333992,33.945386)), and 26 of the 39 Nyika clusters are on the North-East Plateau. The biggest Vwaza cluster (V1) is 27.56 hectares (about 39 football pitches) at -11.081478, 33.500286 ([open in Google Maps](https://www.google.com/maps?q=-11.081478,33.500286)).

**Why can land change? Common causes in Malawi:**

- Cutting trees for charcoal, firewood or building poles
- Bushfires and burning (large bright patches on grassland plateaus are sometimes fire scars, but only a field check can say)
- New gardens and farmland creeping into protected land
- Seasonal changes in wetlands, dambos, rivers and floodplains (Vwaza Marsh is a seasonal wetland that fills and dries)
- New buildings, roads, paths or tracks
- Natural regrowth or tree planting, which also shows up as change

**Important: these are early-warning maps, not proof.** They show WHERE the land changed, not WHY. A bright spot is a reason to go and look, not evidence that anyone did something wrong. The satellite data has not been checked on the ground.

**How rangers, village committees and partners can use the GPS points.**

1. Open the tables below, `data/nyika_alphaearth_hotspots.csv`, `data/vwaza_alphaearth_hotspots.csv` or the tables on the map. Each row gives a latitude and longitude in decimal degrees, for example -10.333992, 33.945386. The minus sign means south of the equator.
2. Tap a link in the table to open the spot in Google Maps, or copy the two numbers (with the comma) and paste them into the Google Maps search box or any phone navigation app. You can also open `data/nyika_alphaearth_hotspots.geojson` or `data/vwaza_alphaearth_hotspots.geojson` in QGIS or Google Earth to see the outlines.
3. Look at the place: is there new cutting, burning, farming, building or a river or wetland shift? Take dated photos, note the GPS point, and who you spoke to.
4. Report what you find to the park management, so the cause is recorded and the maps can be improved.

**Nyika: the 10 biggest places to check first (tap a link to open Google Maps).** 1 hectare is about 1.4 football pitches.

| Place | GPS point (copy and paste into Google Maps) | Open in Google Maps | Size (ha) | About this many football pitches |
|---|---|---|---|---|
| N1 | -10.333992, 33.945386 | [Open map](https://www.google.com/maps?q=-10.333992,33.945386) | 853.20 | 1,200 |
| N2 | -10.215162, 33.850888 | [Open map](https://www.google.com/maps?q=-10.215162,33.850888) | 482.48 | 680 |
| N3 | -10.226672, 33.896253 | [Open map](https://www.google.com/maps?q=-10.226672,33.896253) | 377.92 | 530 |
| N4 | -10.272635, 33.900785 | [Open map](https://www.google.com/maps?q=-10.272635,33.900785) | 100.88 | 140 |
| N5 | -10.923859, 33.799809 | [Open map](https://www.google.com/maps?q=-10.923859,33.799809) | 75.36 | 110 |
| N6 | -10.284326, 33.920441 | [Open map](https://www.google.com/maps?q=-10.284326,33.920441) | 61.84 | 87 |
| N7 | -10.467396, 33.717755 | [Open map](https://www.google.com/maps?q=-10.467396,33.717755) | 61.25 | 86 |
| N8 | -10.925664, 33.812391 | [Open map](https://www.google.com/maps?q=-10.925664,33.812391) | 60.38 | 85 |
| N9 | -10.463981, 33.725141 | [Open map](https://www.google.com/maps?q=-10.463981,33.725141) | 45.16 | 63 |
| N10 | -10.34359, 33.902525 | [Open map](https://www.google.com/maps?q=-10.34359,33.902525) | 39.23 | 55 |

**Vwaza Marsh: the 10 biggest places to check first.**

| Place | GPS point (copy and paste into Google Maps) | Open in Google Maps | Size (ha) | About this many football pitches |
|---|---|---|---|---|
| V1 | -11.081478, 33.500286 | [Open map](https://www.google.com/maps?q=-11.081478,33.500286) | 27.56 | 39 |
| V2 | -11.149326, 33.452485 | [Open map](https://www.google.com/maps?q=-11.149326,33.452485) | 19.07 | 27 |
| V3 | -10.940202, 33.449347 | [Open map](https://www.google.com/maps?q=-10.940202,33.449347) | 11.47 | 16 |
| V4 | -11.124518, 33.44984 | [Open map](https://www.google.com/maps?q=-11.124518,33.44984) | 10.94 | 15 |
| V5 | -10.960356, 33.458162 | [Open map](https://www.google.com/maps?q=-10.960356,33.458162) | 9.46 | 13 |
| V6 | -10.954733, 33.458968 | [Open map](https://www.google.com/maps?q=-10.954733,33.458968) | 7.82 | 11 |
| V7 | -11.007332, 33.324031 | [Open map](https://www.google.com/maps?q=-11.007332,33.324031) | 7.41 | 10 |
| V8 | -11.161106, 33.439386 | [Open map](https://www.google.com/maps?q=-11.161106,33.439386) | 7.37 | 10 |
| V9 | -11.066127, 33.503091 | [Open map](https://www.google.com/maps?q=-11.066127,33.503091) | 6.92 | 10 |
| V10 | -11.174993, 33.468669 | [Open map](https://www.google.com/maps?q=-11.174993,33.468669) | 6.85 | 10 |

**Landmarks named on the map** (copy and paste into Google Maps):

| Place on the map | Latitude, longitude (copy and paste) | Open in Google Maps |
|---|---|---|
| Chelinda (Nyika) | -10.58696, 33.81153 | [Open map](https://www.google.com/maps?q=-10.58696,33.81153) |
| Rumphi | -11.01599, 33.85877 | [Open map](https://www.google.com/maps?q=-11.01599,33.85877) |
| Kazuni (Vwaza Marsh) | -11.13489, 33.64953 | [Open map](https://www.google.com/maps?q=-11.13489,33.64953) |

Chitipa town (-9.70261, 33.27482) lies north of the map frame, so it is not labelled.

Base map and place names: land is shown in soft sand, Lake Malawi in pale blue. Natural Earth (public domain) supplies the country outlines, the Malawi-Zambia border (approximate) and the lake outline. Place positions were checked against OpenStreetMap on 23 December 2026 (c) OpenStreetMap contributors, ODbL.

**Words used in the technical sections below.** "Change score" (also called cosine distance) is a number from 0 (identical) upwards (very different). The top 1% of Nyika starts at 0.1725 and the top 1% of Vwaza starts at 0.1023. "p95" and "p99" mean the level that the top 5% and top 1% of squares reach. "Embedding" means the 64-number fingerprint for each square.

## Headline numbers (technical)

| | Nyika National Park | Vwaza Marsh Wildlife Reserve |
|---|---|---|
| Boundary source | OSM relation 8186111 | WDPA 4648 |
| Area analysed | 309,959.27 ha | 98,067.03 ha |
| Pixels (10 m), all valid in all years | 30,995,986 | 9,806,656 |
| 2017 vs 2025 median / mean | 0.0255 / 0.0335 | 0.0318 / 0.0354 |
| 2017 vs 2025 p95 / p99 | 0.0735 / 0.1725 | 0.0671 / 0.1023 |
| Area at or above own p99 | 3,099.6 ha | 980.67 ha |
| Hotspot clusters (at least 5 ha) | 39 (2,471.97 ha) | 19 (167.95 ha) |
| Clusters within 1 km of boundary | 3 (71.15 ha) | 1 (7.37 ha) |

Median change vs the 2017 embedding by year (Nyika / Vwaza): 2018 0.0199 / 0.0175, 2019 0.0198 / 0.0183, 2020 0.0308 / 0.0263, 2021 0.0511 / 0.0573, 2022 0.0517 / 0.0502, 2023 0.0416 / 0.0390, 2024 0.0477 / 0.0431, 2025 0.0255 / 0.0318.

Largest year-to-year median step: Nyika 2024-2025 (0.0314); Vwaza 2020-2021 (0.0285), with 2024-2025 at 0.0214.

Nyika top clusters: N1 853.2 ha at -10.333992, 33.945386 (mean change 0.3176, 6,775 m from boundary, North-East Plateau sector); N2 482.48 ha; N3 377.92 ha; N4 100.88 ha. The North-East Plateau sector holds 26 of the 39 clusters (2,141.19 ha) and 4.953% of its pixels are at or above the Nyika p99.

Vwaza top clusters: V1 27.56 ha at -11.081478, 33.500286 (mean change 0.1344, 8,277 m from boundary); V2 19.07 ha; V3 11.47 ha; V4 10.94 ha.

## Files in this repository

- maps/nyika_vwaza_alphaearth_change_2017_2025.svg: overview map of change 2017 to 2025 for both parks.
- maps/nyika_vwaza_alphaearth_hotspot_zooms.svg: close-ups of the biggest places.
- data/nyika_alphaearth_hotspots.csv and data/vwaza_alphaearth_hotspots.csv: ranked change clusters with GPS points (latitude, longitude in decimal degrees).
- data/nyika_alphaearth_hotspots.geojson and data/vwaza_alphaearth_hotspots.geojson: the outlines of the same clusters, for QGIS, Google Earth or other mapping tools.
  A large cluster can be drawn as several outline pieces, so the same rank can appear more than once in the GeoJSON files (the CSV files have one row per cluster).

## Caveats

Indicative screening only. Annual embeddings are not ground-truthed, and a cluster is a candidate change zone, not confirmed mining, clearing or encroachment. Large values can come from fire, vegetation, land cover or seasonal and sensor effects. Check each cluster against higher-resolution imagery and field knowledge before drawing conclusions.

## Data sources and attribution

- **AlphaEarth Foundations Satellite Embedding dataset (V1, annual, 2017-2025):** produced by Google and Google DeepMind, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit "Google / Google DeepMind, AlphaEarth Foundations Satellite Embedding dataset". Reference: Brown, C. F. et al. (2025), "AlphaEarth Foundations: An embedding field model for accurate and efficient global mapping from sparse label data", arXiv:2507.22291. The maps and tables in this repository are our own derived change screening based on that dataset.
- **Copernicus Sentinel-2** (contains modified Copernicus Sentinel data): one of the satellite sources that the AlphaEarth embeddings are built from.
- **Natural Earth** (public domain): country outlines, the Malawi-Zambia border (approximate) and the Lake Malawi outline.
- **OpenStreetMap** (c) OpenStreetMap contributors, licensed under the [ODbL](https://www.openstreetmap.org/copyright): park boundary parts and place positions.
- Park boundaries are provisional (World Database on Protected Areas and OpenStreetMap) and are not an official survey.

## Contact

Robert Sacranie Tech, Monkey Bay, Lake Malawi. Email: robert.sacranie.tech@gmail.com
