```R
tri_waters <- DEL(silicate::inlandwaters[c(3, 4, 6), ])
tri_waters$vertex <-   tri_waters$vertex %>%
  dplyr::mutate(x_ = scales::rescale(x_, c(0, ncol(volcano))),
                y_ = scales::rescale(y_, c(0, nrow(volcano))))

r <- palr::image_raster(volcano)
tri_mesh <- as.mesh3d(tri_waters, image_texture = r)
## todo test file path, clean up file, png sanity, range of texcoords, color of material (not black) etc
mesh_plot(tri_mesh)


cc <- ceramic::cc_location(cbind(131.037, -25.3456562), buffer = c(1800, 1200))
el <- ceramic::cc_elevation(cc)
library(anglr)
mesh <- as.mesh3d(el, image_texture = cc, triangles = TRUE)
mesh_plot(mesh)


mesh2 <- as.mesh3d(el, image_texture = cc, triangles = TRUE, 
                   max_triangles = ncol(mesh$it) * 4)
mesh_plot(mesh2)

cc <- ceramic::cc_location(raster::extent(100, 120, -50, -10))
g <- as.mesh3d(raster::crop(gebco, raster::extent(70, 160, -70, 10)), 
               image_texture = cc, max_triangles = 80000)
mesh_plot(g)
if (!is.null(x$ib)) {
  id <- x$ib
}
if (!is.null(x$it)) {
  id <- x$it
}
x <- g
x$meshColor <- "faces"
b <- raster::brick(x$material$texture)
b <- raster::setExtent(b, raster::extent(0, 1, 0, 1))
rgb0 <- raster::extract(b, t(x$texcoords[1:2, ]))

red <- sqrt(colMeans(matrix(rgb0[id,   1] ^2, dim(id)[1L]), na.rm = TRUE))
green <- sqrt(colMeans(matrix(rgb0[id, 2] ^2, dim(id)[1L]), na.rm = TRUE))
blue <- sqrt(colMeans(matrix(rgb0[id,  3] ^2, dim(id)[1L]), na.rm = TRUE))
#      x$material$color <- rgb(red, green, blue, maxColorValue = 255)
x$material$color <- colourvalues::convert_colour(cbind(red, green, blue))


g2 <- as.mesh3d(raster::crop(gebco, raster::extent(70, 160, -70, 10)), max_triangles = 80000)
g2$material$color <- colourvalues::colour_values(g2$vb[3, g2$it[1, ]])
g2$material$color[!x$material$color ==  "#000000"] <- 
  x$material$color[!x$material$color == "#000000"]

mesh_plot(g2)



```