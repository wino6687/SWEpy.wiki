SWEpy has a nifty web scraper inside of it called ```nsidcDownloader```, which can be used to scrape any files from the MEaSUREs CETB database. If you have special requirements that prevent you from using the automated web scraping provided from SWEpy, then you can use the web scraper separately and then go back and use SWEpy for subsetting and concatenation if you please!

MEaSUREs Files have the following file path structure:

```
https://n5eil01u.ecs.nsidc.org/MEASURES/NSIDC-0630.001/2010.01.01/NSIDC-0630-EASE2_N6.25km-F17_SSMIS-2010001-19H-M-SIR-CSU-v1.3.nc
```

SWEpy builds file paths with the following parameters that can be set by the user:

```
    url_template = "{protocol}://{server}/{datapool}/{dataset}.{version}/{date1:%Y.%m.%d}" \
                    "/{dataset}-{projection}_{grid}{resolution}-{platform}_{sensor}" \
                    "-{date2:%Y%j}-{channel}-{pass}-{algorithm}-{input}-{dataversion}.nc"
```

NOTE: There are two dates because certain years have Julian dates a day behind the normal date. This has to do with the Local time of day calculation of files that span more than a single date. The aggregation can assign a prior day's Julian data, so this is best left available to the user to manually alter. 