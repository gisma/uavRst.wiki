Canopy Height Model from Lidar data using lidR
================

Digital Terrain and Surface Models
==================================

There are pretty much possible combinations of creating DSMs based on the `lidR` packagae. There are even more if one likes to adapt use `GRASS GIS` or the `LasTools` libraries. However we are focussing on the very comfortable implementation of [lidR package](https://github.com/Jean-Romain/lidR).

Canopy Height Models
--------------------

Canopy Height Models (CHM) can, in theory, be easily derived from airborne LiDAR data. Since they are rasterized, they can be comprehended as an aggregated simplification of the underlying 3D point cloud model. CHMs are obviously representing the **tree** canopy. In addition it should be noted that a reliable CHM should has removed all other above-ground features such as buildings etc.

Nevertheless in practice using authority provided LiDAR data may yield some massive limitations. However CHMs are very useful for all kind of forest and ecological management, for conservation biology and a lot of other topics.

### Prerequisites

First we have to set up the project. Because some operations are making heavy use of hard disk we create a fix structure.

``` r
##- load libraries
devtools::install_github("gisma/uavRst", ref = "master")
require(link2GI)
require(mapview)
require(lidR)

# define project and project subfolders
projRootDir<-tempdir()
project_folders = c("data/lidar/level0/",
                    "data/lidar/level1/",
                    "data/lidar/level1/example/",
                    "data/lidar/level2/",
                    "run/", "src/","doc/")   

# create pathes and list of variables pointing to them  
path<-link2GI::initProj(projRootDir = projRootDir,
                        projFolders = project_folders)

# get some viridis colors
pal = mapview::mapviewPalette("mapviewTopoColors")

##- define projection
proj4 = "+proj=utm +zone=32 +datum=WGS84 +units=m +no_defs +ellps=WGS84 +towgs84=0,0,0"

##- get the data NOTE file size is about 12MB
utils::download.file(url="https://github.com/gisma/gismaData/raw/master/uavRst/data/lidR_data.zip",
                     destfile=paste0(path$data_lidar_level1_example,"chm.zip"))
unzip(paste0(path$data_lidar_level1_example,"chm.zip"),
      exdir = path$data_lidar_level1_example,  overwrite = TRUE)


##- Get all *.las files of a folder into a list
  las_files = list.files(path$data_lidar_level1_example,
                         pattern = glob2rx("*.las"),
                         full.names = TRUE)
##- check the real and assumed extent and correct it if necessary  
  uavRst::llas2llv0(las_files,path$data_lidar_level1)
```

    ## 
    ## : checking extent of las file... /tmp/RtmpMt06bc/data/lidar/level1/example//cut_16.las 
    ## : new extend... 476750 5631750 477000 5632000

### (Re)classify ground points using a lidR catalog

The most crucial part of generating a DSM or DTM ist the basic classification of the so called ground points. Usually the data provider will perform it as a service. Nevertheless it seems to be very recommended to control this step by yourself.

First of all we create an [lidR](https://github.com/Jean-Romain/lidR) meta data frame called `catalog`. This is pretty comfortable concept for dealing with huge data sets and poor computer resources. Even if not necessary we use the `uavRst` wrapper function to do so.

``` r
##- create lidR catalog
mof_snip<- uavRst::make_lidr_catalog(path = path$data_lidar_level1_example, 
                                     chunksize = 100, 
                                     chunkbuffer = 10, 
                                     proj4=proj4, cores = 4)
```
### Classify the ground points according to the csf approach

``` r
##- add path and name template for the ground classification files we want to create 
lidR::opt_output_files(mof_snip)<-paste0(path$data_lidar_level1_example,"{ID}_csf")

##- analyze ground points
mof_snip_ground_csf<- lidR::lasground(mof_snip, csf())
```

![](Canopy-Height-Model-from-Lidar-data-using-lidR_files/figure-markdown_github/ground2-1.png)

### Digital Surface and Terrain Models (DSM/DTM)

There are pretty much possible combinations of creating DSMs based on the `lidR` packagae. There are even more if one likes to adapt use `GRASS GIS` or the `LasTools` libraries. However we are focussing on the very comfortable implementation of [lidR package](https://github.com/Jean-Romain/lidR).

`lidR` provides some algorithms to classify ground points. For a first attempt we use the three implemented algorithms with slightly different approaches. The `dsmtin` is a linear tin interpolation approach. The `p2r` algorithm tries to artificially make the point cloud denser for a smoother canopy model smoother and getting rid of "empty pixels". the k-nearest neighbor (KNN) approach with an inverse-distance weighting (IDW) is applied for the interpolation to fill the empty pixels. 

NOTE please consult for further information the `lidR` help.

Please also NOTE: In the following example the ground points resulting by the `csf` algorithm are used. 

### dsmtin algorithm

``` r
##- add path and name template for the dsmtin files we want to create 
lidR::opt_output_files(mof_snip_ground_csf)<-paste0(path$data_lidar_level1_example,"{ID}_dsmtin_csf")
dsm_tin_csf <- lidR::grid_canopy(mof_snip_ground_csf, res = 0.5,lidR::dsmtin())
```

![](Canopy-Height-Model-from-Lidar-data-using-lidR_files/figure-markdown_github/dsm1_plot-1.png)

### pitfree algorithm

``` r
##- add path and name template for the pitfree files we want to create 
lidR::opt_output_files(mof_snip_ground_csf)<-paste0(path$data_lidar_level1_example,"{ID}_pitfree_csf")
dsm_pitfree_csf <- lidR::grid_canopy(mof_snip_ground_csf, res = 0.5, 
                                     lidR::pitfree(c(0,2,5,10,15), c(0, 1.5)))
```

![](Canopy-Height-Model-from-Lidar-data-using-lidR_files/figure-markdown_github/dsm1_plot-2.png)

### pr2 algorithm

``` r
##- add path and name template for the pr2 files we want to create 
lidR::opt_output_files(mof_snip_ground_csf)<-paste0(path$data_lidar_level1_example,"{ID}_p2r_csf")
dsm_p2r_csf<- lidR::grid_canopy(mof_snip_ground_csf, res = 0.5, 
                                lidR::p2r(0.2,na.fill = knnidw()))
```

![](Canopy-Height-Model-from-Lidar-data-using-lidR_files/figure-markdown_github/dsm1_plot-3.png)

We reclass the results to get rid of some spurious -Inf results applying the regular min values to the resulting rasters layers.

``` r
# reclass spurious negative values
dsm_tin_csf[dsm_tin_csf<minValue(dsm_tin_csf)]<-minValue(dsm_tin_csf)
dsm_pitfree_csf[dsm_pitfree_csf<minValue(dsm_pitfree_csf)]<-minValue(dsm_pitfree_csf)
dsm_p2r_csf[dsm_p2r_csf<minValue(dsm_p2r_csf)]<-minValue(dsm_p2r_csf)
```

### Comparison of the DSMs
 
If we summarize the results we hardly see any differences in the statistics.

``` r
summary(dsm_tin_csf)
```

    ##            [,1]
    ## Min.    337.858
    ## 1st Qu. 372.850
    ## Median  382.690
    ## 3rd Qu. 397.670
    ## Max.    420.660
    ## NA's      0.000

``` r
summary(dsm_pitfree_csf)
```

    ##            [,1]
    ## Min.    337.858
    ## 1st Qu. 372.850
    ## Median  382.690
    ## 3rd Qu. 397.670
    ## Max.    420.660
    ## NA's      0.000

``` r
summary(dsm_p2r_csf)
```

    ##           [,1]
    ## Min.    337.72
    ## 1st Qu. 372.87
    ## Median  382.78
    ## 3rd Qu. 397.73
    ## Max.    420.66
    ## NA's      0.00

``` r
# plot it 

raster::plot(dsm_tin_csf,col=pal(32),main="csf dsmtin 0.5 DSM")
```

![](Canopy-Height-Model-from-Lidar-data-using-lidR_files/figure-markdown_github/dsm2_plot1-1.png)

``` r
raster::plot(dsm_p2r_csf,col=pal(32),main="csf p2r 0.5 DSM")
```

![](Canopy-Height-Model-from-Lidar-data-using-lidR_files/figure-markdown_github/dsm2_plot1-2.png)

``` r
raster::plot(dsm_pitfree_csf,col=pal(32),main="csf pitfree c(0,2,5,10,15), c(0, 1.5)) 0.5 DSM")
```

![](Canopy-Height-Model-from-Lidar-data-using-lidR_files/figure-markdown_github/dsm2_plot1-3.png)

This looks a bit different if we look at the spatial differences.

``` r
# we need to resample the plus1 pixel 
dsm_p2r_csf<-raster::resample(dsm_p2r_csf[[1]],dsm_pitfree_csf)
r<- dsm_pitfree_csf[[1]]- dsm_tin_csf[[1]]
r[r<minValue(r)]<-minValue(r)
raster::plot(dsm_pitfree_csf- dsm_p2r_csf ,col=pal(32),main="csf pitfree -p2r 0.5 DSM")
```

![](Canopy-Height-Model-from-Lidar-data-using-lidR_files/figure-markdown_github/dsm2_plot3-1.png)

``` r
raster::plot(r ,col=pal(32),main="csf pitfree - tin 0.5 DSM")
```

![](Canopy-Height-Model-from-Lidar-data-using-lidR_files/figure-markdown_github/dsm2_plot3-2.png)

``` r
raster::plot(dsm_p2r_csf- dsm_tin_csf ,col=pal(32),main="csf p2r - tin 0.5 DSM")
```

![](Canopy-Height-Model-from-Lidar-data-using-lidR_files/figure-markdown_github/dsm2_plot3-3.png)

DTM generation
--------------

Same situation with the Digital Terrain Models- WEe are using to different approaches.

### Digital Terrain Model using kmeans inverse distance approach

``` r
lidR::opt_output_files(mof_snip_ground_csf)<-paste0(path$data_lidar_level1_example,"{ID}_knn_csf")
dtm_knn_csf = lidR::grid_terrain(mof_snip_ground_csf, res=0.5,  algorithm = lidR::knnidw())
```

![](Canopy-Height-Model-from-Lidar-data-using-lidR_files/figure-markdown_github/dtm_kmeans-1.png)

``` r
raster::plot(dtm_knn_csf,col=pal(32),main="csf knnidw terrain model")
```

![](Canopy-Height-Model-from-Lidar-data-using-lidR_files/figure-markdown_github/dtm_kmeans-2.png)

### Digital Terrain Model using Delauny Triangulation

``` r
lidR::opt_output_files(mof_snip_ground_csf)<-paste0(path$data_lidar_level1_example,"{ID}_gtin_csf")
dtm_tin_csf = lidR::grid_terrain(mof_snip_ground_csf, res=0.5,  algorithm = lidR::tin())
```

![](Canopy-Height-Model-from-Lidar-data-using-lidR_files/figure-markdown_github/dtm_tin-1.png)

``` r
raster::plot(dtm_tin_csf,col=pal(32),main="csf knnidw terrain model")
```

![](Canopy-Height-Model-from-Lidar-data-using-lidR_files/figure-markdown_github/dtm_tin-2.png)

If we check the difference of both models we see they are identical.

``` r
summary(dtm_tin_csf - dtm_knn_csf)
```

    ##         layer
    ## Min.        0
    ## 1st Qu.     0
    ## Median      0
    ## 3rd Qu.     0
    ## Max.        0
    ## NA's        0

Canopy Height Model (CHM)
-------------------------

The creation of a canopy Height model is a simple difference bettween DSM and DTM.

``` r
raster::plot(dsm_p2r_csf - dtm_knn_csf,col=pal(32), main="dsm_p2r_csf - dtm_knn_csf 0.5m CHM")
```

![](Canopy-Height-Model-from-Lidar-data-using-lidR_files/figure-markdown_github/dtm1-1.png)

``` r
raster::plot(dsm_pitfree_csf - dtm_knn_csf, col=pal(32),main="dsm_pitfree_csf - dtm_knn_csf 0.5m CHM")
```

![](Canopy-Height-Model-from-Lidar-data-using-lidR_files/figure-markdown_github/dtm1-2.png)

``` r
raster::plot(dsm_tin_csf - dtm_knn_csf, col=pal(32),main="dsm_tin_csf - dtm_knn_csf 0.5m CHM")
```

![](Canopy-Height-Model-from-Lidar-data-using-lidR_files/figure-markdown_github/dtm1-3.png)

``` r
summary(dsm_p2r_csf - dtm_knn_csf)
```

    ##              layer
    ## Min.    -0.1687012
    ## 1st Qu. 16.9708176
    ## Median  20.7978516
    ## 3rd Qu. 23.3927917
    ## Max.    32.4472961
    ## NA's     0.0000000

``` r
summary(dsm_pitfree_csf - dtm_knn_csf)
```

    ##              layer
    ## Min.    -0.4230347
    ## 1st Qu. 16.9303665
    ## Median  20.7596283
    ## 3rd Qu. 23.3599625
    ## Max.    32.3883972
    ## NA's     0.0000000

``` r
summary(dsm_tin_csf - dtm_knn_csf)
```

    ##              layer
    ## Min.    -0.4230347
    ## 1st Qu. 16.9303665
    ## Median  20.7596283
    ## 3rd Qu. 23.3599625
    ## Max.    32.3883972
    ## NA's     0.0000000

Conclusions
-----------

Basically most of the results are very similar. That can be easily altered by using extremly diffferent parameters. Nevertheless classifing ground points and extracting raster surfaces from LiDAR data asw provided by the authorthies is pretty stable.
