## Basic Steps
- [x] get LiDAR data from the [USGS LiDAR Explorer](https://apps.nationalmap.gov/lidar-explorer/#/)
- [x] get digital surface model (DSM) and digital terrain model (DTM) from LiDAR data
- [x] DSM - DTM = canopy height model (CHM)
- [x] push CHM's to this repo
- [x] use CHM to estimate individual tree heights
- [x] use CHM to estimate tree volume
- [x] produce reports (e.g. histograms, stats)

### Detailed Steps
...in process...

**Technical note**: this work was done using QGIS 3.44 (from the ubuntugis unstable PPA) on Ubuntu 24.04 LTS. Surprisingly, some QGIS builds (like 3.40 LTS) can't handle LiDAR (.las or .laz files) because they lack PDAL support. Either Flatpak QGIS or QGIS from the ubuntugis unstable PPA (and probably older versions of QGIS as well) seem to be the ways forward for working with LiDAR data as of late 2025.

#### Pain Points
- for Ubuntu folks: flatpak QGIS has PDAL (LiDAR) support but because it's sandboxed, it doesn't work well with SAGA on the host system
- The QGIS Tree Density Calculator plugin is busted as of late 2025

## Possible Enhancements
- [x] get Global Forest Change (GFC) data to account for post-2017 forest loss (TN LiDAR dates to 2016-2017)
  - [x] [create a script](https://gist.github.com/pmgreen/d526d32c2bf24abc07117016a01cc0e7) for getting GFC data using Google Earth Engine
- [x] for statistics and charts set forest threshold to 10'
- [ ] remove areas of recent forest loss from the canopy height models
- [ ] refine parcels
- [ ] test AI plugins for tree detection
  - [x] Tree Eyed
  - [ ] MapFlow
- [ ] do a comparative analysis using [USGS TreeMap data](https://data.fs.usda.gov/geodata/rastergateway/treemap/index.php)
- [ ] document steps taken here in more detail, to save others from unnecessary suffering

## References & Notes
- QGIS and LiDAR ([northrivergeographic.com](https://www.northrivergeographic.com/?s=lidar)): Randal Hale is an outspoken champion for open source GIS, a Tennessean, and a nice guy
- Tree Height from LiDAR with QGIS ([YouTube](https://www.youtube.com/watch?v=yJpm6sBq8Sk)): helpful and concise video from Geospatial School on how to derive digital terrain model (DTM) and digital surface model (DSM) to then generate a canopy height model (CHM)
- Individual Tree Detection ([awf-wiki](https://wiki.awf.forst.uni-goettingen.de/wiki/index.php/Individual_Tree_Detection_(ITC))): outdated (from 2018) and contains errors, but lays out a workflow that may be replicatable.
- How to measure canopy height and volume using QGIS ([YouTube](https://www.youtube.com/watch?v=b4uKe0faI94)): a thorough approach applied to drone imagery
- How to compile SAGA GIS from source on Ubuntu 24.04.3 LTS ([paulshapley.com](https://www.paulshapley.com/2025/08/how-to-compile-saga-gis-from-source-on.html)): it seemed necessary to install SAGA from source on Ubuntu. Thanks to Paul J. Shapley for creating a helpful guide.
- QGIS Plugins installed for this (in alphabetical order)
  - CHM from LiDAR
  - LAS Tools
  - MapFlow (AI)
  - Open LiDAR Toolbox
  - Orfeo Toolbox Provider
  - Point sampling tool
  - Processing Saga NextGen Provider (required compiling SAGA from source; see Pain Points below)
  - Tree Density Calculator (see Pain Points below)
  - Tree Eyed (AI): required manual installation of dependencies (Python modules) within `plugins/tree_eyed/dependencies` as well as download of AI models


