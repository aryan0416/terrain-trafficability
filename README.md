# Terrain Trafficability Mapping

**Where can a vehicle drive?** This project turns satellite elevation data into a GO / SLOW-GO / NO-GO map for a 166 km² area of the Aravalli ridge near Jaipur, India.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![rasterio](https://img.shields.io/badge/rasterio-GeoTIFF-2E7D32)
![QGIS](https://img.shields.io/badge/QGIS-cross--checked-589632?logo=qgis&logoColor=white)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aryan0416/terrain-trafficability/blob/main/Terrain_Trafficability_Prototype.ipynb)

![Trafficability classes over hillshade](images/hillshade_overlay.png)

*Green = GO, yellow = SLOW-GO, red = NO-GO (heavy-truck thresholds).*

## Results

| Class | Slope | Share of area |
| --- | --- | --- |
| GO | below 10° | **84.0%** |
| SLOW-GO | 10° to 20° | **7.2%** |
| NO-GO | 20° and above | **8.8%** |

The same terrain gives different answers for different vehicles:

| Vehicle | GO below | NO-GO from | GO | SLOW-GO | NO-GO |
| --- | --- | --- | --- | --- | --- |
| Light wheeled | 8° | 15° | 81.3% | 7.0% | 11.7% |
| Heavy truck | 10° | 20° | 84.0% | 7.2% | 8.8% |
| Tracked | 20° | 30° | 91.2% | 4.8% | 4.0% |

> The thresholds are examples chosen for this prototype, not official vehicle specifications.

## How it works

```mermaid
flowchart LR
    A[Copernicus 30 m DEM] --> B[Convert degrees to metres]
    B --> C[Compute slope]
    C --> D[Classify by threshold]
    D --> E[Hillshade map]
    D --> F[GeoTIFF for QGIS]
```

1. **Read the elevation raster** with `rasterio`: 480 × 409 pixels, heights from 360 m to 625 m.
2. **Convert pixel size from degrees to metres.** The data is in WGS84 (EPSG:4326), but slope needs ground distance. At this latitude, one pixel is about 27.5 m × 30.7 m.
3. **Compute slope** from the height gradient: `slope = arctan(sqrt((dz/dx)² + (dz/dy)²))`.
4. **Classify** every pixel as GO, SLOW-GO or NO-GO.
5. **Export** a hillshade overlay and a georeferenced GeoTIFF that opens in QGIS.

![Slope map and trafficability classes](images/slope_and_classes.png)

## Cross-check in QGIS

I repeated the workflow in QGIS using GDAL Slope and the Raster Calculator.

| | Python | QGIS / GDAL |
| --- | --- | --- |
| Maximum slope | 61° | 57° |
| Ridge pattern | – | Same |

The two tools estimate slope differently: GDAL uses Horn's 3 × 3 method with one scale factor, while the notebook uses central differences with separate x and y pixel sizes.

## Run it yourself

The elevation file is not stored in this repo, so download it first.

1. Go to [OpenTopography](https://opentopography.org) and choose the **Copernicus GLO-30** global dataset.
2. Select this area and download it as a GeoTIFF:

   | West | South | East | North |
   | --- | --- | --- | --- |
   | 75.9351 | 26.9979 | 76.0685 | 27.1115 |

3. Put the `.tar.gz` or `.tif` file next to the notebook. In Colab, upload it to the session files.
4. Run the notebook:

```bash
git clone https://github.com/aryan0416/terrain-trafficability.git
cd terrain-trafficability
pip install -r requirements.txt
jupyter notebook Terrain_Trafficability_Prototype.ipynb
```

To map another area, use a different elevation file in WGS84 degrees.

## Files

| File | What it is |
| --- | --- |
| `Terrain_Trafficability_Prototype.ipynb` | Full workflow with explanations and outputs |
| `images/` | Maps shown in this README |
| `requirements.txt` | Python packages |

## Limitations

- **Slope only.** Soil, moisture, vegetation, drainage and water are not included.
- **Surface model, not bare ground.** Copernicus GLO-30 includes trees and buildings.
- **30 m resolution.** Small gullies and narrow tracks do not show up.
- **No field validation.** The QGIS check confirms the calculation, not real driving conditions.

## Next steps

- [ ] Drainage from the elevation model (flow accumulation)
- [ ] Vegetation from Sentinel-2 (NDVI)
- [ ] Soil moisture from Sentinel-1 radar
- [ ] Validation against field data

## Data credit

Copernicus GLO-30 Digital Elevation Model, European Space Agency, distributed by [OpenTopography](https://doi.org/10.5069/G9028PQB).

## Author

**Aryan Dahiya**, B.E. CSE (AI & ML), Chandigarh University
[Portfolio](https://aryandahiya.tech) · [LinkedIn](https://linkedin.com/in/aryan-dahiya) · [GitHub](https://github.com/aryan0416)
