High-resolution UAV digital terrain models generated RGB image data
================

Digital Terrain and Surface Models
----------------------------------

Digital Terrain and Surface Models (DTM/DSMs) are probably the most used common data sets ever. High resolution DSM/DTM are nowadays usually derived from LiDAR data. However they have a poor repetition rate, the retrieval is expensive and not always and everywhere possible or available. Lowest budget ready to fly unmanned vehicles (rtf-UAVs) are very suitable to close this gap for a fast and reasonable retrieval of imagery data. Nevertheless due to the fact that optical imagery only can see surfaces and cameras can not take pictures from inside the forests and other more or less opaque structures. As a result the derived dense point clouds (DPCs) are more surface points clouds (SPCs).

The aim of this short tutorial is to show some possibilities to do so.

Prerequisites
-------------

To derive Orthoimages or point clouds one can use between different tools the tutorial data is produced using [Agisoft Photoscan](http://www.agisoft.com) which is a great tool for deriving point clouds and all kind of surface models. In the end of the processing chain you will have an orthorectified image and a dense point cloud. We will use some UAV data from the Marburg Open Forest project.

First we have to set up the project. Becaus a bunch of software is needed we create a fix structure and link them against R.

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

DSM First attempt
-----------------

We take the original resolution without any filtering.

``` r
dsm1 <- uavRst::pc2dsm(lasDir = "lasdata.las",
                      gisdbase_path = projRootDir,
                      grid_size = ".02",
                      GRASSlocation = "dsm",
                      grass_lidar_method = "mean",
                      giLinks = giLinks)
```

    ## :: calculate DSM...
    ## :: convert raw DSM to GeoTiff 
    ## :: fill no data... 
    ## :: smoothing the gap filled DSM... 
    ## :: calculate metadata ...

``` r
pal = mapviewPalette("mapviewTopoColors")
raster::plot(dsm1[[1]],col = pal(100), main ="0.02m  DSM")
```

![](dtm/dtm_files/figure-markdown_github/dsm1-1.png)

DSM second attempt
------------------

We want 0.25 meter resolution without filtering.

``` r
dsm2 <- uavRst::pc2dsm(lasDir = "lasdata.las",
                      gisdbase_path = projRootDir,
                      grid_size = ".25",
                      GRASSlocation = "dsm",
                      grass_lidar_method = "mean",
                      giLinks = giLinks)
```

    ## :: calculate DSM...
    ## :: convert raw DSM to GeoTiff 
    ## :: fill no data... 
    ## :: smoothing the gap filled DSM... 
    ## :: calculate metadata ...

``` r
pal = mapviewPalette("mapviewTopoColors")
raster::plot(dsm2[[1]],col = pal(100), main ="0.25m  DSM")
```

![](dtm/dtm_files/figure-markdown_github/dsm2-1.png)

DSM third attempt
-----------------

Now we want to have a coarser and smoother result, so we can change the filter and resolution options.

``` r
dsm3 <- uavRst::pc2dsm(lasDir = "lasdata.las",
                      gisdbase_path = projRootDir,
                      type_smooth = "gauss",
                      otb_gauss_radius ="3",
                      grid_size = "1",
                      GRASSlocation = "dsm",
                      grass_lidar_method = "mean",
                      giLinks = giLinks)
```

    ## :: calculate DSM...
    ## :: convert raw DSM to GeoTiff 
    ## :: fill no data... 
    ## :: smoothing the gap filled DSM... 
    ## :: calculate metadata ...

``` r
pal = mapviewPalette("mapviewTopoColors")
raster::plot(dsm3[[1]],col = pal(100), main ="2m  DSM smoothed")
```

![](dtm/dtm_files/figure-markdown_github/dsm3%20-1.png)

DTM first attempt
-----------------

It is a bit tricky to get the right setting. There are a lot of problems to deal with. Basically spoken we need to mark all points that are lower in comparison to the direct neighborhoud. However this can be done by several algorithms and tools but all of them are optimized for LiDAR data sets. the example data is preclassified by Agisoft Photoscan but with a high bias. So the crucial parameters is a correct balance of `thin_with_grid`for thinnig the point cloud data and `level_max` for the level of the multi-level spline interpolation.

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

![](dtm/dtm_files/figure-markdown_github/dtm1-1.png) The result does not look very realistic. Lets play with the settings.

DTM second attempt
------------------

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

![](dtm/dtm_files/figure-markdown_github/dtm2-1.png)

## Conclusions

Keeping in mind that we do not have any reliable knowledge of what is surface of the bare ground or buildings forest canopies or whatever, it will be an explorative and adaptive task to optimize the paramter settings for a reliable result.