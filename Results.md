# Estimating tree height and density
Summary results, steps, and references from an attempt to use USGS LiDAR data (latest is from 2016-2017) to estimate tree locations and heights, both on parcels managed by the Narrow Ridge Center and those privately managed by leaseholders.  

NRC-managed parcels | privately-managed parcels
-- | --
<img width="100%" alt="barchart" src="https://github.com/user-attachments/assets/7ce14642-d2de-4d40-a7fe-bf05a3f429b4" /> | <img width="100%" alt="barchart" src="https://github.com/user-attachments/assets/c65d8663-5e71-4248-b893-4731f02ed255" />
<img width="100%" alt="pie" src="https://github.com/user-attachments/assets/45d7efd6-fa38-4d49-8248-4ddea9adf238" /> | <img width="100%" alt="image" src="https://github.com/user-attachments/assets/129b18e1-4a4a-4202-93c8-ebca324baa43" />

## Statistical summary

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