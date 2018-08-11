There are 3 main functions in SWEpy:

1. ```scrape()```

2. ```subset()```

3. ```concatenate()```
Once the class has been instantiated, you don't need to supply any additional information to use these functions. But keep in mind, they are meant to be used one after another; ```scrape``` builds a list of downloaded files for ```subset``` to use, and then ```subset``` does the same for the ```concatenate``` function.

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

2. Scrape, subset, and concatenate your files 

```{python}
swepy.scrape()
swepy.subset()
swepy.concatenate()
```
