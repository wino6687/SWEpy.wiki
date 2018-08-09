There are 3 main functions in SWEpy:

1. ```scrape()```

2. ```subset()```

3. ```concatenate()```

Once the class has been instantiated, you don't need to supply any additional information to use these functions. But keep in mind, they are meant to be used one after another; ```scrape``` builds a list of downloaded files for ```subset``` to use, and then ```subset``` does the same for the ```concatenate``` function. 

