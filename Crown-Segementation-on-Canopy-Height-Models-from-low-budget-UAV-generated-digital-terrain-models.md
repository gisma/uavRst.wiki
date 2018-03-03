Crown Segementation on Canopy Height Models from low-budget UAV generated digital terrain models
================

Crown Segementation
-------------------

The reliable and reproducible segmentation of tree entities also called tree crowns is the basic need for all individual based determination of structure, competition ecological traits and so on. While this kind of segmentation is even hard in real live there are tons of approaches to perform it on LiDAR data. It is crucial to understand that only high end terrestrial 3D scanning together with terrestrial LiDAR will provide reliable data for doing so. Nevertheless let's try. We have to keep in mind that UAV data is not *really* 3D because you will find only a small vertical variation in the height of retrieved point in a column. Due to this we are not able to use the well known LiDAR Segmentation approaches on 3D data. We have to rely on a canopy height model (CHM)

Canopy Height Models
--------------------

Canopy Height Models (CHM) are usually derived from airborne LiDAR data. Since they are rasterized, they can be comprehended as an aggregated simplification of the 3D point cloud model.They are typically representing the **tree** canopy. A reliable CHM has removed all other above-ground features such as buildings etc.

Even using LiDAR data there are some massive limitations with the most CHMs. Same and even worse with UAV 3D point clouds. Nevertheless CHMs are very useful for all kind of forest and ecological management, for conservation biology and a lot of other topics.

The aim of this short tutorial is to show some possibilities to do so.

Prerequisites
-------------

To derive Orthoimages or point clouds one can use between different tools the tutorial data is produced using [Agisoft Photoscan](http://www.agisoft.com) which is a great tool for deriving point clouds and all kind of surface models. In the end of the processing chain you will have an orthorectified image and a dense point cloud. We will use some UAV data from the Marburg Open Forest project.

First we have to set up the project. Because a bunch of software is needed we create a fix structure and link them against R.

``` r
require(uavRst)
require(raster)
require(mapview)
require(link2GI)
pal = mapviewPalette("mapviewTopoColors")
# proj subfolders
projRootDir<-getwd()

paths<-link2GI::initProj(projRootDir = projRootDir,
                         projFolders = c("data/","data/ref/","output/","run/","las/"),
                         global = TRUE,
                         path_prefix = "path_")

# get some colors
pal = mapview::mapviewPalette("mapviewTopoColors")

# get the data
url <- "https://github.com/gisma/gismaData/raw/master/uavRst/lidar_477375_00_5631900_00_477475_00_5632000_00.las"
res <- curl::curl_download(url, "run/lasdata.las")
# make the folders and linkages
giLinks<-uavRst::linkBuilder()
```

    ## 1

Calculation of an CHM
---------------------

We just use or findings from the [dsm/dtm tutorial](https://github.com/gisma/uavRst/wiki/High-resolution-UAV-digital-terrain-models-generated-RGB-image-data). First we calculate a DSM, second a DTM.

Then we need to define first some arguments. Basically what is the minimum , maximum height of an tree and whats the maximum area a crown can cover.

Second we take the results and simply subtract them from each other.

``` r
dsm1 <- uavRst::pc2dsm(lasDir = "lasdata.las",
                      gisdbase_path = projRootDir,
                      type_smooth = "gauss",
                      otb_gauss_radius = 0.5,
                      grid_size = ".25",
                      GRASSlocation = "dsm",
                      grass_lidar_method = "mean",
                      giLinks = giLinks)[[1]]
```

    ## :: calculate DSM...
    ## :: convert raw DSM to GeoTiff 
    ## :: fill no data... 
    ## :: smoothing the gap filled DSM... 
    ## :: calculate metadata ...

``` r
raster::plot(dsm1, col = pal(100), main ="0.25m  DSM 0.5 gauss smoothed")
```

![](Crown-Segementation-on-Canopy-Height-Models-from-low-budget-UAV-generated-digital-terrain-models_files/figure-markdown_github/chm1-1.png)

``` r
# DTM
dtm1 <- uavRst::pc2dtm(lasDir = paste0("lasdata.las"),
                      gisdbase_path = projRootDir,
                      thin_with_grid = "0.5",
                      level_max = "4" ,
                      grid_size = "0.25",
                      giLinks = giLinks)[[1]]
```

    ## 
    ## :: reducing the point density...
    ## :: classify ground points (LAStools) ...
    ## :: calculate metadata ...

``` r
raster::plot(dtm1,col = pal(100), main ="0.25m  DTM 4 times spline smoothed")
```

![](Crown-Segementation-on-Canopy-Height-Models-from-low-budget-UAV-generated-digital-terrain-models_files/figure-markdown_github/chm1-2.png)

``` r
# setting up the paramters 
proj4 = "+proj=utm +zone=32 +datum=WGS84 +units=m +no_defs +ellps=WGS84 +towgs84=0,0,0 "
maxCrownArea = 150
minTreeAlt = 2

# due to the different smoothing approaches we should resample
dsm1 <- raster::resample(dsm1, dtm1 , method = 'bilinear')

# calculate CHM
chmR <- dsm1 - dtm1

# reset negative values to 0
chmR[chmR<0]<-0

raster::plot(chmR,col = pal(100), main ="0.25m  CHM")
```

![](Crown-Segementation-on-Canopy-Height-Models-from-low-budget-UAV-generated-digital-terrain-models_files/figure-markdown_github/chm1-3.png) \#\# Results The derived CHM is not bad at all. It can compare to the LiDAR derived and is pretty reliable.

Conclusions
-----------

We want to have a result that keeps the canopy structures as much as possible. This is even more important because of the relative homogenous UAV point cloud.

In the end it is like all science, try it and write it down...
