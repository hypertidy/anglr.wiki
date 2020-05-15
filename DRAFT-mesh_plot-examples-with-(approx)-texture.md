``` r
  library(anglr)  ## remotes::install_github("hypertidy/anglr")

  xx <- silicate::inlandwaters[c(3, 4, 6), ]
tri_waters <- DEL(xx)
tri_waters$vertex <-   tri_waters$vertex %>%
  dplyr::mutate(x_ = scales::rescale(x_, c(0, ncol(volcano))),
                y_ = scales::rescale(y_, c(0, nrow(volcano))))

r <- palr::image_raster(volcano)
tri_mesh <- as.mesh3d(tri_waters, image_texture = r)
#> writing texture image to C:\Users\MICHAE~1\AppData\Local\Temp\RtmpCWAVyC\fileeac34515e6e.png
## todo test file path, clean up file, png sanity, range of texcoords, color of material (not black) etc
mesh_plot(tri_mesh)
#> Warning in mesh_plot.mesh3d(tri_mesh): mesh object has a texture path, but
#> cannot be displayed natively in 2D graphics (try plot3d)
#> mesh plot will be displayed with an approximate colouring from the texture image
```

![](https://i.imgur.com/w1dqTqH.png)

``` r

del_waters <- DEL0(xx, max_area = 4e9)
del_waters$vertex <-   del_waters$vertex %>%
  dplyr::mutate(x_ = scales::rescale(x_, c(0, ncol(volcano)+20)),
                y_ = scales::rescale(y_, c(-10, nrow(volcano)+5)))

del_mesh <- as.mesh3d(del_waters, image_texture = r)
#> writing texture image to C:\Users\MICHAE~1\AppData\Local\Temp\RtmpCWAVyC\fileeac58927b0f.png
mesh_plot(del_mesh)
#> Warning in mesh_plot.mesh3d(del_mesh): mesh object has a texture path, but
#> cannot be displayed natively in 2D graphics (try plot3d)
#> mesh plot will be displayed with an approximate colouring from the texture image
```

![](https://i.imgur.com/9IhsIVU.png)

``` r

cc <- ceramic::cc_location(cbind(131.037, -25.3456562), buffer = c(1800, 1200))
#> Preparing to download: 12 tiles at zoom = 15 from 
#> https://api.mapbox.com/v4/mapbox.satellite/
#> Warning in showSRID(uprojargs, format = "PROJ", multiline = "NO"): Discarded
#> ellps unknown in CRS definition: +proj=merc +lon_0=0 +k=1 +x_0=0 +y_0=0
#> +R=6378137 +units=m +no_defs
#> Warning in showSRID(uprojargs, format = "PROJ", multiline = "NO"): Discarded
#> datum unknown in CRS definition
#> Warning in showSRID(uprojargs, format = "PROJ", multiline = "NO"): Discarded
#> ellps unknown in CRS definition: +proj=merc +lon_0=0 +k=1 +x_0=0 +y_0=0
#> +R=6378137 +units=m +no_defs
#> Warning in showSRID(uprojargs, format = "PROJ", multiline = "NO"): Discarded
#> datum unknown in CRS definition
el <- ceramic::cc_elevation(cc)
#> Preparing to download: 12 tiles at zoom = 15 from 
#> https://api.mapbox.com/v4/mapbox.terrain-rgb/
#> Warning in showSRID(uprojargs, format = "PROJ", multiline = "NO"): Discarded
#> ellps unknown in CRS definition: +proj=merc +lon_0=0 +k=1 +x_0=0 +y_0=0
#> +R=6378137 +units=m +no_defs

#> Warning in showSRID(uprojargs, format = "PROJ", multiline = "NO"): Discarded
#> datum unknown in CRS definition
#> Warning in showSRID(uprojargs, format = "PROJ", multiline = "NO"): Discarded
#> ellps unknown in CRS definition: +proj=merc +lon_0=0 +k=1 +x_0=0 +y_0=0
#> +R=6378137 +units=m +no_defs
#> Warning in showSRID(uprojargs, format = "PROJ", multiline = "NO"): Discarded
#> datum unknown in CRS definition
#> Warning in showSRID(uprojargs, format = "PROJ", multiline = "NO"): Discarded
#> ellps unknown in CRS definition: +proj=merc +lon_0=0 +k=1 +x_0=0 +y_0=0
#> +R=6378137 +units=m +no_defs
#> Warning in showSRID(uprojargs, format = "PROJ", multiline = "NO"): Discarded
#> datum unknown in CRS definition
#> Warning in showSRID(uprojargs, format = "PROJ", multiline = "NO"): Discarded
#> ellps unknown in CRS definition: +proj=merc +lon_0=0 +k=1 +x_0=0 +y_0=0
#> +R=6378137 +units=m +no_defs
#> Warning in showSRID(uprojargs, format = "PROJ", multiline = "NO"): Discarded
#> datum unknown in CRS definition
#> Warning in showSRID(uprojargs, format = "PROJ", multiline = "NO"): Discarded
#> ellps unknown in CRS definition: +proj=merc +lon_0=0 +k=1 +x_0=0 +y_0=0
#> +R=6378137 +units=m +no_defs
#> Warning in showSRID(uprojargs, format = "PROJ", multiline = "NO"): Discarded
#> datum unknown in CRS definition
#> Warning in showSRID(uprojargs, format = "PROJ", multiline = "NO"): Discarded
#> ellps unknown in CRS definition: +proj=merc +lon_0=0 +k=1 +x_0=0 +y_0=0
#> +R=6378137 +units=m +no_defs
#> Warning in showSRID(uprojargs, format = "PROJ", multiline = "NO"): Discarded
#> datum unknown in CRS definition
#> Warning in showSRID(uprojargs, format = "PROJ", multiline = "NO"): Discarded
#> ellps unknown in CRS definition: +proj=merc +lon_0=0 +k=1 +x_0=0 +y_0=0
#> +R=6378137 +units=m +no_defs
#> Warning in showSRID(uprojargs, format = "PROJ", multiline = "NO"): Discarded
#> datum unknown in CRS definition
#> Warning in showSRID(uprojargs, format = "PROJ", multiline = "NO"): Discarded
#> ellps unknown in CRS definition: +proj=merc +lon_0=0 +k=1 +x_0=0 +y_0=0
#> +R=6378137 +units=m +no_defs
#> Warning in showSRID(uprojargs, format = "PROJ", multiline = "NO"): Discarded
#> datum unknown in CRS definition
#> Warning in showSRID(uprojargs, format = "PROJ", multiline = "NO"): Discarded
#> ellps unknown in CRS definition: +proj=merc +lon_0=0 +k=1 +x_0=0 +y_0=0
#> +R=6378137 +units=m +no_defs
#> Warning in showSRID(uprojargs, format = "PROJ", multiline = "NO"): Discarded
#> datum unknown in CRS definition
#> Warning in showSRID(uprojargs, format = "PROJ", multiline = "NO"): Discarded
#> ellps unknown in CRS definition: +proj=merc +lon_0=0 +k=1 +x_0=0 +y_0=0
#> +R=6378137 +units=m +no_defs
#> Warning in showSRID(uprojargs, format = "PROJ", multiline = "NO"): Discarded
#> datum unknown in CRS definition
#> Warning in showSRID(uprojargs, format = "PROJ", multiline = "NO"): Discarded
#> ellps unknown in CRS definition: +proj=merc +lon_0=0 +k=1 +x_0=0 +y_0=0
#> +R=6378137 +units=m +no_defs
#> Warning in showSRID(uprojargs, format = "PROJ", multiline = "NO"): Discarded
#> datum unknown in CRS definition
#> Warning in showSRID(uprojargs, format = "PROJ", multiline = "NO"): Discarded
#> ellps unknown in CRS definition: +proj=merc +lon_0=0 +k=1 +x_0=0 +y_0=0
#> +R=6378137 +units=m +no_defs
#> Warning in showSRID(uprojargs, format = "PROJ", multiline = "NO"): Discarded
#> datum unknown in CRS definition
mesh <- as.mesh3d(el, image_texture = cc, triangles = TRUE)
#> Warning in showSRID(uprojargs, format = "PROJ", multiline = "NO"): Discarded
#> ellps unknown in CRS definition: +proj=merc +lon_0=0 +k=1 +x_0=0 +y_0=0
#> +R=6378137 +units=m +no_defs

#> Warning in showSRID(uprojargs, format = "PROJ", multiline = "NO"): Discarded
#> datum unknown in CRS definition
#> Warning in showSRID(uprojargs, format = "PROJ", multiline = "NO"): Discarded
#> ellps unknown in CRS definition: +proj=merc +lon_0=0 +k=1 +x_0=0 +y_0=0
#> +R=6378137 +units=m +no_defs
#> Warning in showSRID(uprojargs, format = "PROJ", multiline = "NO"): Discarded
#> datum unknown in CRS definition
#> writing texture image to C:\Users\MICHAE~1\AppData\Local\Temp\RtmpCWAVyC\fileeac3a4749ff.png
mesh_plot(mesh)
#> Warning in mesh_plot.mesh3d(mesh): mesh object has a texture path, but cannot be
#> displayed natively in 2D graphics (try plot3d)
#> mesh plot will be displayed with an approximate colouring from the texture image
```

![](https://i.imgur.com/WUHVgdl.png)

``` r


mesh2 <- as.mesh3d(el, image_texture = cc, triangles = TRUE, 
                   max_triangles = ncol(mesh$it) * 4)
#> Warning in showSRID(uprojargs, format = "PROJ", multiline = "NO"): Discarded
#> ellps unknown in CRS definition: +proj=merc +lon_0=0 +k=1 +x_0=0 +y_0=0
#> +R=6378137 +units=m +no_defs

#> Warning in showSRID(uprojargs, format = "PROJ", multiline = "NO"): Discarded
#> datum unknown in CRS definition
#> Warning in showSRID(uprojargs, format = "PROJ", multiline = "NO"): Discarded
#> ellps unknown in CRS definition: +proj=merc +lon_0=0 +k=1 +x_0=0 +y_0=0
#> +R=6378137 +units=m +no_defs
#> Warning in showSRID(uprojargs, format = "PROJ", multiline = "NO"): Discarded
#> datum unknown in CRS definition
#> writing texture image to C:\Users\MICHAE~1\AppData\Local\Temp\RtmpCWAVyC\fileeac5aca3476.png
mesh_plot(mesh2)
#> Warning in mesh_plot.mesh3d(mesh2): mesh object has a texture path, but cannot
#> be displayed natively in 2D graphics (try plot3d)
#> mesh plot will be displayed with an approximate colouring from the texture image
```

![](https://i.imgur.com/cqdvQg1.png)

``` r

cc <- ceramic::cc_location(raster::extent(100, 120, -50, -10))
#> Warning in .couldBeLonLat(x, warnings = warnings): CRS is NA. Assuming it is
#> longitude/latitude
#> Preparing to download: 15 tiles at zoom = 5 from 
#> https://api.mapbox.com/v4/mapbox.satellite/
#> Warning in showSRID(uprojargs, format = "PROJ", multiline = "NO"): Discarded
#> ellps unknown in CRS definition: +proj=merc +lon_0=0 +k=1 +x_0=0 +y_0=0
#> +R=6378137 +units=m +no_defs

#> Warning in showSRID(uprojargs, format = "PROJ", multiline = "NO"): Discarded
#> datum unknown in CRS definition
#> Warning in showSRID(uprojargs, format = "PROJ", multiline = "NO"): Discarded
#> ellps unknown in CRS definition: +proj=merc +lon_0=0 +k=1 +x_0=0 +y_0=0
#> +R=6378137 +units=m +no_defs
#> Warning in showSRID(uprojargs, format = "PROJ", multiline = "NO"): Discarded
#> datum unknown in CRS definition
g <- as.mesh3d(raster::crop(gebco, raster::extent(70, 160, -70, 10)), 
               image_texture = cc, max_triangles = 80000)
#> writing texture image to C:\Users\MICHAE~1\AppData\Local\Temp\RtmpCWAVyC\fileeac487b759.png
mesh_plot(g)
#> Warning in mesh_plot.mesh3d(g): mesh object has a texture path, but cannot be
#> displayed natively in 2D graphics (try plot3d)
#> mesh plot will be displayed with an approximate colouring from the texture image
```

![](https://i.imgur.com/zTILRcH.png)

<sup>Created on 2020-05-15 by the [reprex package](https://reprex.tidyverse.org) (v0.3.0)</sup>
