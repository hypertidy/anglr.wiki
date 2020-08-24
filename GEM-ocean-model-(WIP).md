These data, provided by Andrew Meijers are stored in the data repository in an efficient file-backed array form. 

The GEM model 

http://onlinelibrary.wiley.com/doi/10.1029/2010JC006832/abstract

 

The collection currently contains "salinity", "temperature", "U velocity" and "V velocity". ("Gamma" is available but not yet linked to the R data structures). 

```R
library(ff)
## raadtools, local copy
load(file.path(getOption("default.datadir"), "model/GEM/gem.Rdata"))
 
## for example (colour scales are relative)
## surface salinity, first time step
image(sal$x, sal$y, sal$x1[[1]][,,1,1], main = format(sal$t[1], "%Y %b %d"), col = raadtools::sst.pal(100))
 
## 12th depth
image(sal$x, sal$y, sal$x1[[1]][,,12,1], main = format(sal$t[1], "%Y %b %d"), col = raadtools::sst.pal(100))

```

![GEM ocean model (4d salt, temperature properties) in Southern Ocean](https://user-images.githubusercontent.com/4107631/91023958-90cbfa00-e63a-11ea-8618-21d373cc9242.png)


These data are stored across three binary files, each at the 16Gb limit for 2^31-1  doubles. Hence, the sal$x1 object is a list of 3 objects, each linked to files "sal_250", "sal_500", "sal_728" where the number refers to the final time slice in each array.   "_250" and "_500" have dimension  c(1080, 188, 36, 250), while "_728" has dimension  c(1080, 188, 36, 228).

 

These data are absolutely faithful to the originally provided .mat files, though they went through several awkward conversion stages on limited hardware (in 2009). 

 

Tools to wrap the need for separate objects is available, but needs updating.  The original code was written to take old temperature at depth data from archival tags, and invert the GEM function to provide a predicted SSH at the surface (thanks to Sokolov). 

There's also code to take a seal track in coordinates X, Y, Z, T and interpolate values for each of these variables.  