Once you have instantiated the ```Analysis``` class, you are ready to find the onset of melt dates for each pixel over the time series. 

This is done by taking each pixel as a time series, then running through every year of the time series, determining which day each pixel reaches zero. This is a cumbersome task, so the function is written to automatically take advantage of a multiprocessing pool using every core on your machine. 

When the pool finished processing, a DataFrame is returned that contains a row for each date in the time series, and a corresponding count for how many pixels reached zero on that day. 

```
df = a.count_melt_onset()
df.head()

	time	count
0	1993-01-01	2
1	1993-01-02	0
2	1993-01-03	0
3	1993-01-04	0
4	1993-01-05	0

```

Once you have your DataFrame, you can use the ```melt_date_year()``` function to create a simple dictionary with each key being a year and each value being the DataFrame of values. This makes for easy plotting and comparison. 

```
year_df = a.melt_date_year(df)
```

See the plotting page of the Analysis section for an example of plotting this. 