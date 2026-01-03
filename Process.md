## Basic Steps
- [x] get LiDAR data from the [USGS LiDAR Explorer](https://apps.nationalmap.gov/lidar-explorer/#/)
- [x] get digital surface model (DSM) and digital terrain model (DTM) from LiDAR data
- [x] DSM - DTM = canopy height model (CHM)
- [x] push CHM's to this repo
- [x] use CHM to estimate individual tree heights
- [x] use CHM to estimate tree volume
- [x] produce reports (e.g. histograms, stats)

For more detail: [detailed steps](https://github.com/pmgreen/narrowridge/wiki/Detailed-steps)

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
