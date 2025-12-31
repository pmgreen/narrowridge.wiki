# Estimating tree height and density
Summary results, steps, and references from an attempt to use USGS LiDAR data (latest is from 2016-2017) to estimate tree locations and heights, both on parcels managed by the Narrow Ridge Center and those privately managed by leaseholders.  

## Summary results
<img width="45%" alt="nrc managed barchart" src="https://github.com/user-attachments/assets/f98d8a84-d4bc-40f4-86b2-5df29fa44887" />
<img width="45%" alt="privately managed barchart" src="https://github.com/user-attachments/assets/c834366b-9a21-4554-80c8-445e4b8d33e8" />

_Bar charts of 'seed points' (estimated tree locations and heights)_

***
<img width="43%" alt="image" src="https://github.com/user-attachments/assets/312b3b9b-492c-439a-8e6c-ce3037f15c44" />
<img width="45%" alt="image" src="https://github.com/user-attachments/assets/d80f3239-fb65-47dc-acee-84591184c137" />



_Pie charts showing forested vs. non-forested areas (where 'forested' means vegetation over 10 ft. tall)_
***

<google-sheets-html-origin><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}-->
Statistic | NRC managed | privately managed
-- | -- | --
Count | 13098 | 7532
Sum | 584558 | 330295
Mean | 44.6296 | 43.8522
Median | 46 | 47
St dev (pop) | 18.201 | 19.3578
St dev (sample) | 18.2017 | 19.3591
Minimum* | 3 | 3
Maximum | 115 | 106
Range | 112 | 103
Minority | 97 | 94
Majority | 52 | 53
Variety | 102 | 97
Q1 | 31 | 31
Q3 | 57 | 57
IQR | 26 | 26
Missing (null) values | 0 | 0 

_Statistics on the same seed point data from the QGIS statistical summary tool<br />
\* 3' minimum is arbitrary_ [**TODO**: make this 10']

***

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

## Enhancements
- [x] get Global Forest Change (GFC) data to account for post-2017 forest loss (TN LiDAR dates to 2016-2017)
  - [x] [create a script](https://gist.github.com/pmgreen/d526d32c2bf24abc07117016a01cc0e7) for getting GFC data using Google Earth Engine
- [ ] for statistics and charts set forest threshold to 10'
- [ ] remove areas of recent forest loss from the canopy height models
- [ ] refine parcels
- [ ] test AI plugins for tree detection
  - [x] Tree Eyed
  - [ ] MapFlow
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

## Pain Points
- for Ubuntu folks: flatpak QGIS has PDAL (LiDAR) support but because it's sandboxed, it doesn't work well with SAGA on the host system
- The QGIS Tree Density Calculator plugin is busted as of late 2025

**Technical note**: this work has been done using QGIS 3.44 (from the ubuntugis unstable PPA) on Ubuntu 24.04 LTS. Surprisingly, some QGIS builds (like 3.40 LTS) can't handle LiDAR (.las or .laz files) because they lack PDAL support. Either Flatpak QGIS or QGIS from the ubuntugis unstable PPA (and probably older versions of QGIS as well) seem to be the ways forward for working with LiDAR data as of late 2025.
