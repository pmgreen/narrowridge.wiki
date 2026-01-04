## for review / replication

**Technical note**: this work was done using QGIS 3.44 (from the ubuntugis unstable PPA) on Ubuntu 24.04 LTS.

### grab LiDAR data & add it to QGIS
1. https://apps.nationalmap.gov/lidar-explorer/#/
1. search address (upper right) 
1. under LiDAR, define an Area of Interest (AOI)
1. Ctrl+drag mouse, results appear on the right
1. download LiDAR within AOI
1. open QGIS
1. Layer > Add Layer > Add Point Cloud layer... (or drag and drop) to add LiDAR data to QGIS project
1. Point cloud data management > Clip (to clip LiDAR data to parcel boundaries)

**Note:** All of the following steps were done twice, once for NRC-managed and again for leaseholder-managed parcels

### get digital surface model (DSM) and digital terrain model (DTM) from LiDAR data
1. Get the Digital Terrain Model (DTM) 
   - Processing tool: Export to raster (using triangulation)
   - Filter expression: `Classification = 2` (ground classification)
   - Save to tif
1. Get the Digital Surface Model (DSM)  
   - Processing tool: Export to raster (using triangulation)
   - Filter expression: `ReturnNumber = 1 AND (Classification != 7 OR Classification != 18)` (first returns minus noise)
   - Save to tif

### create canopy height model (CHM) from DSM and DTM
1. Processing tool: Raster calculator
1. select the DSM and DTM layers exported above
1. Expression`"dsm@1" - "dtm@1"`
1. save to tif

***
### use CHM to estimate individual tree heights
the following is an adaptation of [this AWF-Wiki page on Individual Tree Detection](https://wiki.awf.forst.uni-goettingen.de/wiki/index.php/Individual_Tree_Detection_(ITC)) (last edited 2018)
#### smooth out the CHM layer
1. install Orfeo Toolbox (OTB) plugin
1. Processing tool: OTB `Smoothing`
1. `Smoothing type`: `gaussian`
1. `Standard deviation`: `2`
1. export to tif

#### use smoothed CHM to estimate tree crown locations (as seed points)
installed and used standalone [SAGA GIS](https://saga-gis.sourceforge.io/) app because the QGIS SAGA plugin lacked the `Watershed segmentation` tool (see References & Notes below)
1. Open SAGA GIS standalone app
1. Browse to guassian-smoothed tif created above
1. Right click and `Open`
1. Under Data (top left), right click and `Add Layer to map`
1. Geoprocessing tool: Imagery > Segmentation > Watershed segmentation
1. Output: `Segment ID`
1. Seed Points: `<create>`
1. Method: `Maxima`
1. right click > `Save as...` > `*.shp`
1. add this shapefile to QGIS project as a new layer

### produce reports (e.g. histograms, stats) using Google Sheets
1. click on the seed point shapefile (from the step above)
2. Export > `Save As...` > Excel
3. Import Excel spreadsheet into Google Drive (for ease of chart making)
4. _Optional:_ format the tree height value as an integer (it's just cleaner)
5. Visualize tree heights and counts:
   - Insert Column chart
   - x axis is `chm`, check `Aggregate` 
6. Visualize forested vs. non-forested areas:
   - Create a new column using the formula `=IF(D150<10, "Non-forest", "Forest")` (taking 10 feet as the threshold)
   - Insert pie chart
   - Data Range is the new column ('Forest' vs. 'Non-forest'), check `Aggregate`
7. Get statistical summaries
   - in QGIS right click on seed point layer View > Statistical Summary > field is `chm`
   - to add to spreadsheet, etc.: `Copy Statistics to Clipboard` (a little icon at the bottom of the stats window)

***
### push CHM layers to this Kart repo
using command line; could also use the Kart plugin
1. `cd path/to/narrowridge repo`
1. `kart pull` 
1. `kart add-dataset chm_nrc_managed`
1. `kart add-dataset chm_privately_managed`
1. `kart commit -m adding chm`
1. `kart push`

***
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

#### Pain Points
- for Ubuntu folks: some QGIS builds (like 3.40 LTS) can't handle LiDAR (.las or .laz files) because they lack PDAL support. Either Flatpak QGIS or QGIS from the ubuntugis unstable PPA (and probably older versions of QGIS as well) seemed to be the ways forward for working with LiDAR data as of late 2025
- flatpak QGIS has PDAL (LiDAR) support but because it's sandboxed, it doesn't work well with SAGA on the host system (so it may not be possible to use the SAGA Next Gen plugin)
- The QGIS Tree Density Calculator plugin is busted as of late 2025