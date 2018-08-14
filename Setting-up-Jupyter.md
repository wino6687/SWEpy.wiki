Jupyter provides an easy environment for working with SWEpy. You don't have to use it, but it is the easiest way to do it! 

### 1. Activate conda environment 

```{python}
source activate swepy_env
```

Sometimes you need to use:
```{python}
conda activate swepy_env
```

### 2. Install ipykernel


```{python}
source activate swepy_env
python -m ipykernel install --user --name <env name> --display-name "<display name>"
```
**Do not include the brackets <>**

### 3. Launch Jupyter

```{python}
jupyter notebook
```

### 4. Make new notebook in preferred directory

### 5. Check to make sure your new environment is available in the kernel options
