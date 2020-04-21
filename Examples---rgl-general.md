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