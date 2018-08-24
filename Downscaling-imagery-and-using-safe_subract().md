In order to visualize SWE, you must first downscale the 3.125km files to match the resolution of the 6.25km files.  There is not a known optimal method for downscaling the higher resolution data. For general use, using sci-kit image's ```block_reduce()``` function will allow you to use several different methods for downscaling (mean is a good place to start).

Once you have downscaled your high resolution band, you may notice that your 19H and 37H bands are not exactly the same size. Depending on your chosen study area, your two bands may not completely line up, which is why the ```safe_subtract()``` is included in SWEpy. 

```safe_subtract()``` takes two matrices, picks the smaller of the two, and chops the larger matrix to match. Basically we are just shaving off the extra rows/columns that prevent the two images from lining up. 

### Example Use:

```{python}

```