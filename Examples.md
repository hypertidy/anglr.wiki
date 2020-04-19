# Uluru

https://twitter.com/mdsumner/status/1251800819495694337/photo/1

```R
cc <- ceramic::cc_location(cbind(131.037, -25.3456562),
                           buffer = c(1800, 1200), 
                           zoom = 17)
el <- ceramic::cc_elevation(cc)
library(anglr)
mesh <- as.mesh3d(el, image_texture = cc)
clear3d(type= "lights")
clear3d(type= "bboxdeco")

light3d(45, 75)
plot3d(mesh, specular = "black")
rgl::aspect3d("iso")
rgl::bg3d("#111111")
```

## Hawaii

https://twitter.com/mdsumner/status/1251807688398233600

```R
cc <- ceramic::cc_location(cbind(-155.45, 19.61),
                           buffer = c(85000, 85000), zoom = 11)
#raster::plotRGB(cc)
el <- ceramic::cc_elevation(cc, zoom = 10)
library(anglr)
mesh <- as.mesh3d(el, image_texture = cc)
library(rgl)
plot3d(mesh, specular = "black", axes = FALSE, b)
clear3d(type= "lights")
clear3d(type= "bboxdeco")
light3d(45, 75)
rgl::aspect3d(1, 1, .1)
rgl::bg3d("#111111")

```
## Precipitous Bluff

https://twitter.com/mdsumner/status/1251810265848442880/photo/1

```R
cc <- ceramic::cc_location(cbind(146.57, -43.48),
                           buffer = c(8000, 11000), zoom = 14)
raster::plotRGB(cc)
el <- ceramic::cc_elevation(cc, zoom = 13)
library(anglr)
mesh <- as.mesh3d(el, image_texture = cc)
library(rgl)
plot3d(mesh, specular = "black", axes = FALSE)
clear3d(type= "lights")
clear3d(type= "bboxdeco")
light3d(45, 75)
rgl::aspect3d("iso")
rgl::bg3d("#111111")

```
