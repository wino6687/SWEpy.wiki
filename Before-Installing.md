### 1. Create Earthdata Login:
In order to use SWEpy for web scraping, you must have [Earthdata Credentials](https://urs.earthdata.nasa.gov/). Signing up for a NASA Earthdata account is free and gets you access to all kinds of great data!

### 2. Edit ```.condarc``` file (if using conda, recommended)

Your ```.condarc``` must contain the following channels:
```
channels:
    - conda-forge
    - wino6687
    - defaults
```

