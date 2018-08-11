There are a couple ways to install SWEpy in your local environment:

### 1. Install SWEpy Using Conda (Recommended)

Make sure your ```.condarc``` files reflects the example on the [Before Installing](https://github.com/wino6687/SWEpy/wiki/Before-Installing) page

```{python}
conda install swepy
```

### 2. Install SWEpy Using Pip:

Pip will not install all of the dependencies, so you will manually have to install them including gdal, which is easier to work with in conda.

```{python}
pip install swepy
```

### 3. Install Full Environment From Yaml:

There is a yaml file in the main repository that can be used to create a new conda environment for using SWEpy. It will install all the dependencies for you.

```{python}
conda env create -f swepy_env.yml
```

## Important: Install ipykernel (if using Jupyter) for new environment:

```{python}
source activate swepy_env
python -m ipykernel install --user --name <env name> --display-name "<display name>"
```
**Do not include the brackets <>**