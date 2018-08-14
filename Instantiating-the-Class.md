SWEpy is meant for web scraping, geographically subsetting, and concatenating imagery from the [MEaSUREs CETB](http://nsidc.org/data/nsidc-0630) dataset. 

The basic workflow involves scraping some files, subsetting them, and then concatenating into one single time cube.
#### SWEpy needs four key things to be Instantiated:
1. Upper Left and Lower Right Bounding Coordinates

2. Start and End Dates 

3. Working directory Path 

4. Username and Password for Earthdata 

#### Example: 
```{python}
upper_left = [lon_upleft, lat_upleft]
lower_right = [lon_lowright, lat_lowright]

start = datetime.date(startY, startM, startD)
end = datetime.date(endY, endM, endD)

path = os.getcwd()

username = <username>
password = <password>

swepy = swepy(path, start, end, upper_left, lower_right, username, password, high_res = True)
```

With this information given to the class, you have given SWEpy enough information to start downloading files. SWEpy will automatically choose some settings based off of the information you gave:

* Morning images will be used (opposed to evening)

* 19H and 37H 6.25km and 3.125km images will be downloaded respectively

* SWEpy will choose grid (N,T,S) based on bounding coordinates 

* the optimal sensor (F11 --> F19) for each year will be used 

You can see all of the optimized choices SWEpy is set to make [here](https://github.com/wino6687/SWEpy/wiki/Scrape_all%28%29-optimized-choices)

### How to scrape an entire grid with no bounding coordinates

SWEpy allows for you to scrape an entire grid (N,T,S) instead of passing bounding coordinates to scrape on. 
* North = "N"
* South = "S"
* Equator = "T"

```{python}
upper_left = "N"
lower_right = "N"
```
