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

# proj subfolders
projRootDir<-getwd()
#setwd(paste0(projRootDir,"run"))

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

Calculation of a DSM and DTM
----------------------------

We just use or findings from the [dsm/dtm tutorial](https://github.com/gisma/uavRst/wiki/High-resolution-UAV-digital-terrain-models-generated-RGB-image-data). First we calculate a DSM, second a DTM.

``` r
# set the gridsize 
actual_grid_size <- 0.5
# n of aspline iterations
lev_max <- 4
# gauss filter size
gauss<-0.5

# calculate dsm
dsm1 <- uavRst::pc2dsm(lasDir = "lasdata.las",
                      gisdbase_path = projRootDir,
                      type_smooth = "gauss",
                      otb_gauss_radius = gauss,
                      grid_size = actual_grid_size,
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
raster::plot(dsm1, col = pal(100), main =paste(actual_grid_size,"m  DSM ",gauss," gauss smoothed"))
```

![](Crown-Segementation-on-Canopy-Height-Models-from-low-budget-UAV-generated-digital-terrain-models_files/figure-markdown_github/chm1-1.png)

``` r
# DTM
dtm1 <- uavRst::pc2dtm(lasDir = paste0("run/lasdata.las"),
                      gisdbase_path = projRootDir,
                      thin_with_grid = "0.5",
                      level_max = lev_max ,
                      grid_size = actual_grid_size,
                      giLinks = giLinks)[[1]]
```

    ## 
    ## :: reducing the point density...
    ## :: classify ground points (LAStools) ...
    ## :: calculate metadata ...

``` r
raster::plot(dtm1,col = pal(100), main =paste(actual_grid_size,"m  DTM ",lev_max," times spline smoothed"))
```

![](Crown-Segementation-on-Canopy-Height-Models-from-low-budget-UAV-generated-digital-terrain-models_files/figure-markdown_github/chm1-2.png)

Calculation of a CHM
--------------------

Then we need to define first some arguments. Basically what is the minimum , maximum height of an tree and whats the maximum area a crown can cover.

Second we take the results and simply subtract them from each other.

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

raster::plot(chmR,col = pal(100), main =paste(actual_grid_size,"m  CHM"))
```

![](Crown-Segementation-on-Canopy-Height-Models-from-low-budget-UAV-generated-digital-terrain-models_files/figure-markdown_github/chm2-1.png) \#\# Crown Segmentation

Now we can start with the segmentation of the derived CHM. It is twofold again. First we have to identify potential treepositions, second we use this positions to start a seeded region growing tree crown segmentation algorithm.

``` r
# identify potential treepositions
tPos <- uavRst::treePos(chmR,
                        minTreeAlt = minTreeAlt,
                        minCrownArea = 1,
                        maxCrownArea = maxCrownArea,
                        join = 1, 
                        thresh = 0.35,
                        giLinks = giLinks )
```

    ## 
    ## :: start crown identification...
    ## :: run pre-segmentation...
    ## :: filter results...
    ## :: find max height position...
    ## :: calculate  chm  statistics
    ## :: find max height position...
    ##      split polygons...
    ##      analyze 674 polygons
    ##      assuming 0.25 cm resolution and an average of 25 sqm/polygon
    ##        calculaton time is approx.:   11  min
    ##      max height coords search...

``` r
# again we fix spurious location errors
tPos<-raster::resample(tPos, chmR , method = 'bilinear')

# and reset negative tree heights to zero
tPos[tPos<=0]<-0

# writing of the mandantory raster for the seeded segmentation
raster::writeRaster(tPos,paste0(path_run,"treePos.tif"),overwrite = TRUE,NAflag = 0)
raster::writeRaster(chmR,paste0(path_run,"chm.sdat"),overwrite = TRUE,NAflag = 0)
```

    ## class       : RasterLayer 
    ## dimensions  : 203, 203, 41209  (nrow, ncol, ncell)
    ## resolution  : 0.5, 0.5  (x, y)
    ## extent      : 477374, 477475.5, 5631899, 5632001  (xmin, xmax, ymin, ymax)
    ## coord. ref. : NA 
    ## data source : /home/creu/dev/R/uavRst.wiki/run/chm.sgrd 
    ## names       : layer 
    ## values      : 0, 31.28371  (min, max)

``` r
# call tree crown segmentation 
crowns <- uavRst::chmSegmentation( treePos = tPos,
                                   chm =chmR,
                                   minTreeAlt = 3,
                                   neighbour = 0,
                                   majority_radius = 5,
                                   thVarFeature = 1.,
                                   thVarSpatial = 1.,
                                   thSimilarity = 0.003,
                                   giLinks = giLinks )
```

    ## ::: run main segmentation...
    ## Verify specified path to SAGA command line program...
    ## Verify specified path to SAGA modules...
    ## DoneSearch for SAGA command line program and modules... 
    ## Done
    ## 
    ## 
    ## SAGA Version: 3.0.0
    ## 
    ## library path: /usr/local/lib/saga/
    ## library name: libimagery_segmentation
    ## library     : Segmentation
    ## tool        : Seeded Region Growing
    ## author      : B. Bechtel, O. Conrad (c) 2008
    ## processors  : 4 [4]
    ## 
    ## Load grid: /home/creu/dev/R/uavRst.wiki/run/treePos.sgrd...
    ## Load grid: /home/creu/dev/R/uavRst.wiki/run/chm.sgrd...
    ## 
    ## 
    ## Parameters
    ## 
    ## 
    ## Grid system: 0.5; 203x 203y; 477374.24x 5631899.36y
    ## Seeds: treePos
    ## Features: 1 object (chm)
    ## Segments: Segments
    ## Similarity: Similarity
    ## Seeds: Seeds
    ## Normalize: no
    ## Neighbourhood: 4 (von Neumann)
    ## Method: feature space and position
    ## Variance in Feature Space: 1.000000
    ## Variance in Position Space: 1.000000
    ## Similarity Threshold: 0.003000
    ## Refresh: no
    ## Leaf Size (for Speed Optimisation): 256
    ## 
    ## Save grid: /home/creu/dev/R/uavRst.wiki/run/crowns.shp...
    ## :: calculate  chm  statistics
    ## segmentation finsihed...

``` r
raster::plot(chmR, col = pal(50), main =paste(actual_grid_size,"m  CHM"))
raster::plot(crowns,col=grey(0:100/100,alpha=0.25), add = T)
```

![](Crown-Segementation-on-Canopy-Height-Models-from-low-budget-UAV-generated-digital-terrain-models_files/figure-markdown_github/seg1-1.png)

Results
-------

The derived CHM is not that bad at all. It shows a pretty fair normalisation of the canopy height even in pretty structured terrain. As you may notice there is an altitude difference of almost 60 m in an area covering 100 by 100 meter. The tree canopy is also pretty structured for a roughly about 120 years old beech wood. Especially *low* and pretty *large* poor structured areas are detected poorly. Nevertheless this is just a question of parameterisation. To summarize the result can be compete to the LiDAR derived results.

Conclusions
-----------

We want to have a result that keeps the canopy structures as much as possible. This is even more important because of the relative homogeneous UAV point cloud.

In the end it is like most applied science, try it and write it down...
