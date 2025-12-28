# Estimating tree height and density
Here are steps and references used to attempt an estimate of tree heights and density within parcels held by the Narrow Ridge Center.

**Technical note** (because the details matter): this work has been done using QGIS 3.44 (from ubuntugis unstable) on Ubuntu 24.04 LTS. Surprisingly, some QGIS builds (like 3.40 LTS) can't handle LiDAR (.las or .laz files) because they lack PDAL support. Either Flatpak QGIS or QGIS from the ubuntugis unstable PPA (and probably older versions of QGIS as well) seem to be the ways forward for working with LiDAR data as of late 2025.

## Preliminary results
### NRC managed parcels

_"Seeds" estimating tree crowns (generated through a multi-stepped process)_

<img width="20%" alt="image" src="https://github.com/user-attachments/assets/0d72abbd-6c9b-483b-990a-533d153ff807" />
<br />
<img width="50%" alt="image" src="https://github.com/user-attachments/assets/36153f56-c68c-4679-82f8-54200d4562bb" />

From the QGIS statistical summary
<google-sheets-html-origin><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}-->
Statistic | Value
-- | --
Count | 13098
Sum | 584558
Mean | 44.6296
Median | 46
St dev (pop) | 18.201
St dev (sample) | 18.2017
Minimum | 3
Maximum | 115
Range | 112
Minority | 97
Majority | 52
Variety | 102
Q1 | 31
Q3 | 57
IQR | 26
Missing (null) values | 0

### Leaseholder managed parcels
... in process ...

## Basic Steps
- [x] get LiDAR data from the [USGS LiDAR Explorer](https://apps.nationalmap.gov/lidar-explorer/#/)
- [x] get digital surface model (DSM) and digital terrain model (DTM) from LiDAR data
- [x] DSM - DTM = canopy height model (CHM)
- [x] push CHM's to this repo
- [ ] use CHM to estimate individual tree heights
- [ ] use CHM to estimate tree volume
- [ ] produce meaningful reports (e.g. histograms, stats)

### Enhancements
- [x] get Global Forest Change (GFC) data to account for post-2017 forest loss (TN LiDAR dates to 2016-2017)
  - [x] [create a script](https://gist.github.com/pmgreen/d526d32c2bf24abc07117016a01cc0e7) for getting GFC data using Google Earth Engine
- [ ] remove areas of forest loss from the canopy height models and repeat the last two steps above
- [ ] refine parcels
- [ ] test AI tools (Tree Eyed, MapFlow)
- [ ] document steps taken here, to save others from unnecessary suffering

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
  - Tree Density Calculator (busted; see Pain Points)
  - Tree Eyed (AI): required manual installation of dependencies (Python modules) within `plugins/tree_eyed/dependencies` as well as download of AI models

## Pain Points
- for Ubuntu folks: flatpak QGIS has PDAL (LiDAR) support but because it's sandboxed, it does not work well with SAGA on the host system
- The QGIS Tree Density Calculator plugin is busted (as of late 2025)
