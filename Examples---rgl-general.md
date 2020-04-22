These examples aren't anything to do with anglr, they're just interesting, or silly. 


## Human face with texture image

https://twitter.com/mdsumner/status/1252536495371517952/photo/1

```R

data(humface, package = "Rvcg")
humface$texcoords <- scales::rescale(humface$vb[1:2, ])
humface$material <- list(color = "#FFFFFF", 
        texture = system.file("textures/worldsmall.png", 
                              mustWork = TRUE, package = "rgl"))
library(rgl)
plot3d(humface)

```

## ALT Human face with texture image

https://twitter.com/mdsumner/status/1252567882203947010/photo/1

```R
data(dummyhead, package = "Rvcg")
x <- dummyhead.mesh
x$vb[1:3, ] <- scales::rescale(x$vb[1:3, ], c(-6378137, 6378137))
x$texcoords <- t(reproj::reproj(t(x$vb[c(3, 1, 2), ]), 
                                source = "+proj=geocent +ellps=sphere", 
                                target = "+proj=longlat")[,1:2])

x$texcoords <- rbind(scales::rescale(x$texcoords[1, ]),
                     scales::rescale(x$texcoords[2, ], c(0.1, 1.05)))
x$material <- list(color = "#FFFFFF", 
        texture = system.file("textures/worldsmall.png", 
                              mustWork = TRUE, package = "rgl"))
library(rgl)
plot3d(x)
```

## Convert human face to raster (FAST)

```R




data("humface", package = "Rvcg")
x <- humface
## set the grid extent and res (squarish pixels)
ratio <- diff(range(x$vb[2,]))/diff(range(x$vb[1,]))
n <- 128
grid <- raster::raster(raster::extent(t(x$vb[1:2, ])), 
                       nrows = n * ratio, ncols = n)

## coordinates of the pixels (centres)
rxy <- raster::xyFromCell(grid, seq_len(raster::ncell(grid)))
## triangle index - rows are .vx0, .vx1, .vx2 for geometry pkg
tri <- t(x$it)
## ID for pixels + weighting per each triangle corner
pid0 <- geometry::tsearch(x$vb[1, ], x$vb[2, ], tri, rxy[, 1], 
                          rxy[, 2], bary = TRUE)
## prepare 
ok <- !is.na(pid0$idx)
## zap the grid values for safety
suppressWarnings(grid <- raster::setValues(grid, NA_real_))
## populate with weighted sum of relevant value at triangle corner
grid[ok] <- colSums(rep(x$vb[3, t(tri[pid0$idx[ok]])], each = 3) * 
                      t(pid0$p)[, ok])

raster::plot(grid, col = grey.colors(21), 
             breaks = quantile(grid, seq(0, 1, length = 22), na.rm = TRUE))
```