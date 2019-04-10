```swepy.process``` contains the functionality needed to quickly clean large cubes of temperature brightness data. 

There is functionality for:
-  Cleaning out the erroneous spikes that appear in the 37GHz files
-  Vectorized forward filling along time axis 
-  Applying Sav-Gol filter along time axis 

**Basic Workflow:** 
- After using ```SWEpy``` to download/subset/concatenate your imagery, you can use ```swepy.process``` to load your files into numpy arrays and clean/smooth them temporally with vectorized numpy functionality. 

- Both ```swepy.concatenate()``` and ```swepy.scrape_all()``` return a tuple of the final files ```(file19, file37)```

```
from swepy.process import process
from swepy.swepy import swepy

files = swepy.scrape_all()
tb19, tb37 = process.get_array(files[0], files[1])
clean19 = process.vector_clean(tb19)
clean37 = process.vector_clean(tb37) 
filtered19 = process.apply_filter(clean19) 
filtered37 = process.apply_filter(clean37)
```

Now, we have two numpy arrays that contain no missing values, and have been temporally smoothed with a Sav-Gol filter. 