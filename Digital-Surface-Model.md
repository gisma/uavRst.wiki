Untitled
================

Digital Surface Model
---------------------

Digital Surface Models (DSMs) are very useful and common data sets in numerous spatial and environmental problems such as ecological, hydrological or meteorological and so on. High resolution DSM/DTM are nowadays usually derived from LiDAR data. However this is expensive and not always and everywhere available. Lowest Budget ready to fly unmanned vehicles (rtf-UAVs) are very suitable to close this gap for a fast and reasonable retrieval of imagery data and and as a derivative of it dense point clouds (DPCs).

## Prerequisites
To derive Orthoimages or point clouds one can use between different tools the tutorial data is produced using [Agisoft Photoscan](http://www.agisoft.com) which is a great tool for deriving point clouds and all kind of surface models. 
In the end of the processing chain you will have an orthorectified image and a dense point cloud. We will use some UAV data from the Marburg Open Forest project.
First we have to set up the project. This is obviously more than usually  due  to the fact that a bunch of software needs to be linked against R.

``` r
## Loading required package: uavRst
require(uavRst)
require(raster)
# set up working directories
# proj subfolders
projRootDir<-setwd(tempdir())
paths<-link2GI::initProj(projRootDir = projRootDir,
                         projFolders = c("data/","data/ref/","output/","run/","las/"),
                         global = TRUE,
                         path_prefix = "path_")
# linking the tools
giLinks<-linkBuilder()

# getting the point cloud data 
url <- "https://github.com/gisma/gismaData/raw/master/uavRst/lidar_477375_00_5631900_00_477475_00_5632000_00.las"
res <- curl::curl_download(url, "lasdata.las")

```

No we can start with the function that creates a digital surface model from a uav based point cloud. 


``` r
dsm <- uavRst::pc2dsm(lasDir = "lasdata.las",
                      gisdbase_path = projRootDir,
                      otb_gauss_radius =".1",
                      grid_size = ".25",
                      GRASSlocation = "dsm",
                      grass_lidar_method = "mean",
                      giLinks = giLinks)
```

and finally visualize it

``` r
raster::plot(dsm[[1]])
```

![](chmuav_files/figure-markdown_github/dsm-1.png)

Including Plots
---------------

You can also embed plots, for example:

![](chmuav_files/figure-markdown_github/pressure-1.png)

Note that the `echo = FALSE` parameter was added to the code chunk to prevent printing of the R code that generated the plot.
