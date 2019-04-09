```swepy.process``` contains the functionality needed to quickly clean large cubes of temperature brightness data. 

There is functionality for:
-  Cleaning out the erroneous spikes that appear in the 37GHz files
-  Vectorized forward filling along time axis 
-  Applying Sav-Gol filter along time axis 

**Basic Workflow:** 
- After using ```SWEpy``` to download/subset/concatenate your imagery, you can use ```swepy.process``` to load your files into numpy arrays and clean/smooth them temporally with vectorized numpy functionality. 