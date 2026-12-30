# Rugby LiDAR Terrain Analysis (QGIS)

Self-taught personal project, December 2026. I used free Environment Agency LiDAR height data to map the ground between Rugby and Draycote Water in QGIS: a shaded relief map, 2 m contours and ground height profiles, then checked the results against routes I know on foot.

![Relief map of south Rugby with 2 m contours](images/relief-map.png)

## What I made
- **Shaded relief map:** a hillshade of the 1 m ground model, with a colour ramp from low (blue and green) to high (orange and red) laid over it at 50% opacity. Vertical exaggeration was applied to the hillshade for visual clarity, because the area is fairly flat.
- **Contours at 2 m intervals,** labelled with their height, generated from the ground model.
- **Ground height profiles** drawn with the Profile Tool plugin, including a section from Draycote Water north onto the higher ground.
- **A basemap check:** the LiDAR was overlaid on OpenStreetMap to confirm features such as Draycote Water, the A45 and old railway embankments line up correctly.

### How the map was built up
| Hillshade only | Colour ramp over hillshade |
|---|---|
| ![Hillshade](images/hillshade.png) | ![Colour relief](images/colour-relief.png) |

![LiDAR tile overlaid on OpenStreetMap between Rugby and Draycote Water](images/basemap-overlay.png)

### Height profile: Draycote Water to the main road
The red line runs about 1.3 km from the middle of Draycote Water north to the main road near Dunchurch.

![Profile line drawn across the contours](images/profile-line-map.png)

![Ground height profile along the line](images/profile-draycote.png)

- The first 250 m is flat at about 91 m: this is the reservoir surface, which LiDAR records as level.
- The ground then climbs about 20 m in roughly 200 m up the bank of the reservoir basin, where the contours are tightly packed.
- From about 450 m the line crosses a gentle plateau at 108 to 112 m, with a small dip near 800 m.
- The last 400 m rises steadily to about 117 m at the main road, giving about 29 m of climb overall.

### Height profile: my running route
I also traced a loop I run regularly, about 3.5 km, to see how much climbing it really has.

![Running route traced on the relief map](images/running-route-map.png)

![Ground height profile around the running route](images/running-route-profile.png)

- The route stays between about 97 m and 113 m, so roughly 16 m between its lowest and highest points.
- The main climb comes in the first 800 m, up to about 111 m, followed by rolling ground between 106 m and 110 m.
- The sharp spike near 1,870 m lines up with where the loop crosses the old railway line, so it is a bridge or embankment in the ground model, not a real hill.
- From about 2,000 m the route drops to its lowest point, around 97 m, then rises gently over the last 1.5 km.

## Key findings
- The tile covers about 74 m to 131 m above sea level, roughly 57 m of relief across 5 km.
- Draycote Water shows up as a perfectly flat area with no contours, because LiDAR records the water surface as level ground.
- Closely spaced contours mark the steep slopes down into the reservoir basin and the stream valleys; widely spaced contours mark the flatter plateau in the centre.
- Sharp spikes in some profiles line up with bridges, embankments and cuttings. The ground model can keep these structures, so a spike is not always a real change in the ground.

## Data and method
| Step | Detail |
|---|---|
| Data | Environment Agency LiDAR Composite DTM (2022), 1 m resolution, tile SP47se, downloaded from the Defra Survey Data Download portal |
| Coordinate system | British National Grid (EPSG:27700) |
| Hillshade | QGIS Raster > Analysis > Hillshade (GDAL) |
| Contours | QGIS Raster > Extraction > Contour, 2 m interval, ELEV attribute |
| Profiles | Profile Tool plugin |
| Basemap | OpenStreetMap, aligned with a Helmert transformation (accurate to a few metres) |

## Limitations and what I would do better
- **Hand-drawn profile lines:** I drew the profile routes freehand with a mouse, so the lines drift off the actual paths and roads in places. That adds large inconsistencies to the profiles, especially where the route runs along a slope, because a few metres to one side can mean a different height. To do this properly, I would record the route on my phone with GPS while walking or running it, export the real coordinates (for example as a GPX file), and load them into QGIS so the profile follows the exact path.
- **No independent accuracy check yet:** the next step is to compare LiDAR heights against Ordnance Survey benchmarks or spot heights and report the difference in metres.
- **Basemap transformation:** OpenStreetMap is aligned to a few metres. Survey-grade work would use the OSTN15 grid transformation.
- **Data date and resolution:** the 2022 composite at 1 m resolution will not show newer construction or small features.

## Files
| File | What it is |
|---|---|
| `images/` | Map, contour and profile exports |
| `qgis/Draycote_Centre_to_Main_Road_Elevation_Profile.qgz` | QGIS project for the Draycote profile. The LiDAR tile is not included: download SP47se from the Defra portal and repoint the layer |
| `qgis/Running_Route_Elevation_Profile.qgz` | QGIS project for the running route profile (its hillshade and contour layers need regenerating from the tile) |

## Tools
QGIS · GDAL · Profile Tool plugin · Environment Agency LiDAR

## Data credits
Contains Environment Agency information © Environment Agency and/or database right, licensed under the Open Government Licence v3.0. Basemap © OpenStreetMap contributors.
