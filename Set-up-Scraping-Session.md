## Instantiate the Class
* Class takes username and password for Earthdata and target directory

```{python}
from swepy.nsidcDownloader import nsidcDownloader

## Ways to instantiate nsidcDownloader
nD = nsidcDownloader.nsidcDownloader(username="user", password="pass", folder=".") ## user/pass combo and folder
```
## Provide file to download

* nsidcDownloader takes a dictionary with the type of file to be downloaded (see [here](https://github.com/wino6687/SWEpy/wiki/How-it-Works) for all file parameters)

```{python}
file = {
    "resolution": "3.125km",
    "platform": "F17",
    "sensor": "SSMIS",
    "date": datetime(2015,10,10),
    "channel": "37H"
}

nD.download_file(**file)
```

See the next page [Scripting with web scraper](https://github.com/wino6687/SWEpy/wiki/Scripting-with-Web-Scraper)