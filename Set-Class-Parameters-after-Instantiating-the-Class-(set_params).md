The set_params function can be useful if you want to either change or add information that was previously not instantiated with the class.

You can change the:
* start and end dates
* username and password for Earthdata
* upper left and lower right bounding coordinates

```{python}
swepy = swepy(os.getcwd(), start = start, end = end, username = username, password = password)

swepy.set_params(ul = [-145, 66], lr = [-166, 73]
```