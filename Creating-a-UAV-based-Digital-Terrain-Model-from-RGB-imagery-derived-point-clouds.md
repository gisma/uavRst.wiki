Digital Terrain Models
----------------------

Digital Surface Models (DTMs) are probably the most used common data sets ever. Same situation as with the Digtal Surface Model. High resolution DSM/DTM are nowadays derived from LiDAR data. However this is expensive and not always and everywhere available. Unfortunately lowest budget ready to fly unmanned vehicles (rtf-UAVs) are **not** very suitable to close this gap for a fast and reasonable retrieval of imagery data due to the fact that optical imagery is a passive way of remote sensing an can not see inside ie forests and other not fully opaque structures. so the derived dense point clouds (DPCs) are more ore less everywhere surface points.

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


url <- "https://github.com/gisma/gismaData/raw/master/uavRst/lidar_477375_00_5631900_00_477475_00_5632000_00.las"
res <- curl::curl_download(url, "run/lasdata.las")
giLinks<-linkBuilder()
```

    ## 1

First attempt
-------------

It is a bit tricky to get the right setting. There are a lot of problems to deal with. Basically spoken we need to mark all points that are lower in comparison to the direct neighborhood. However this can be done by several algorithms and tools but all of them are optimized for LiDAR data sets. The example data is pre-classified by Agisoft Photoscan but with a high bias. So the crucial parameters is a correct balance of `thin_with_grid`for thinning the point cloud data and `level_max` for the level of the multi-level spline interpolation.

``` r
dtm1 <- uavRst::pc2dtm(lasDir = paste0("lasdata.las"),
                      gisdbase_path = projRootDir,
                      thin_with_grid = "1",
                      level_max = "1" ,
                      grid_size = "0.02",
                      giLinks = giLinks)
```

    ## 
    ## :: reducing the point density...
    ## :: classify ground points (LAStools) ...
    ## :: calculate metadata ...

``` r
raster::plot(dtm1[[1]],col = pal(100), main ="0.02m  DTM 1 times spline smoothed")
```

![](https://github.com/gisma/gismaData/blob/master/uavRst/dtm/dtm_files/figure-markdown_github/dtm1-1.png) The result does not look very realistic. Lets play with the settings.

Second attempt
--------------

We want to have a smooth result that keeps the terrain structures as much as possible, so we can change the filter and resolution options. Less Thinning and a higher filter.

``` r
dtm2 <- uavRst::pc2dtm(lasDir = paste0("lasdata.las"),
                      gisdbase_path = projRootDir,
                      thin_with_grid = "0.5",
                      level_max = "4" ,
                      grid_size = "1.",
                      giLinks = giLinks)
```

    ## 
    ## :: reducing the point density...
    ## :: classify ground points (LAStools) ...
    ## :: calculate metadata ...

``` r
raster::plot(dtm2[[1]],col = pal(100), main ="1m  DTM 4 times spline smoothed")
```

![](https://github.com/gisma/gismaData/blob/master/uavRst/dtm/dtm_files/figure-markdown_github/dtm2-1.png)
