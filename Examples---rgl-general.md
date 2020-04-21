These examples aren't anything to do with anglr, they're just interesting. 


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
