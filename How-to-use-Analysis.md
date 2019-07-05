The ```analysis.Analysis``` class takes the starting date and the cube of SWE data as its two instantiating arguments. Upon instantiation, the SWE cube is stored and an array of year splits is created based off of the starting date and size of the provided cube. 

```
swe = np.zeros(50,100,100)
a = analysis.Analysis(datetime.date(1993,1,1), swe)

print(a.year_splits)

[0, 365, 730, 1095, 1460, 1826, 2191, 2556, 2921, 3287, 3652, 4017, 4382, 4748, 5113]

```

See the next few pages of the wiki for examples of analysis use. 