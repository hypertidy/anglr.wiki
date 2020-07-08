WIP

https://twitter.com/mdsumner/status/1280689482006532096?s=20

```R
#remotes::install_cran("ceramic") ## NOTE ceramic takes extra setup for image servers, so might cache these data
#remotes::install_cran("rgl")
#remotes::install_cran("anglr")
#remotes::install_cran("tigris")
library(tigris)
nv <- counties(state = "Nevada", cb = TRUE)
library(ceramic)
elv <- cc_elevation(nv, max_tiles = 36)
library(anglr)
del <- copy_down(DEL0(nv, max_area = 0.0001), elv)
plot3d(del);rgl::aspect3d(1, 1, .05)
wire3d(del)
rgl::aspect3d(1, 1, .025)

```