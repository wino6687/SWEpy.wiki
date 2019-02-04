If you need to add or change class parameters that are set during class instantiation, you can use their given '''set''' functions.

You can change the:
* start and end dates
* username and password for Earthdata
* upper left and lower right bounding coordinates

```{python}
swepy = swepy(os.getcwd())

swepy.set_grid(ul = [-145, 66], lr = [-166, 73]

swepy.set_login(username = "Test", password = "Test")

swepy.set_dates(start = datetime.date(2010,1,1), end = datetime.date(2010,2,1)
```

## Example Use Cases: 

### Add bounding coordinates to subset after scraping entire grid 

If you scraped the entire North grid, but then you decide you want to subset to your study area, you can pass bounding coordinates using the ```set_params()``` function.

```{python}
swepy.set_grid(ul = [-145,66], lr = [-166, -16])
```

Then you can go ahead and have swepy subset the data you  downloaded: 
```{python}
swepy.subset()
```