# Taoyuan Airport Noise Map 2018–2025

Interactive web map of the aircraft noise zones around Taiwan Taoyuan International Airport, 2018–2025.

**Live map:** https://angus1060219.github.io/taoyuan-noise-map/

Final project for *Spatial Data for Environmental Change Detection* (NCCU, 2026), by Oskari Holmström and Chou Hsin-Yuan.

## What it shows

- The official 60, 65 and 75 dB (DNL) noise contours for each year, 2018–2025 (press Play)
- Village boundaries: click a village to see its residents and noise level
- The 18 noise monitoring stations, with names

## Data

| Data | Source |
|---|---|
| Noise contour maps (INM 7.0d) and station measurements | Taoyuan City Environmental Protection Bureau (airport noise reports) |
| Village population, 2018–2025 | Taoyuan household registration offices |
| Village boundaries | Ministry of the Interior |

The official maps are scanned images. We georeferenced them using the monitoring stations as control points, traced each noise band by colour, and estimated residents inside each band by area share of each village. Resident counts are estimates of registered population, not head counts. This is not an official noise-control zoning map.

## Built with

[MapLibre GL JS](https://maplibre.org/) 4.7.1, loaded from a CDN. No build step: `index.html` + `web_data.js`.
