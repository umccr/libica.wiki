Welcome to the libiap wiki!

The user contributed guide on how to use `libiap` to access IAP web services programatically.

## TL;DR

```
git clone https://github.com/umccr-illumina/libiap.wiki.git
cd libiap.wiki
conda create -n libiap.wiki python=3.8
conda activate libiap.wiki
conda install -c conda-forge notebook
jupyter notebook
```

## Outputs 

Please note, if you are contributing to Wiki, before commit, please clear the Jupyter Notebook outputs.

```
jupyter nbconvert --ClearOutputPreprocessor.enabled=True --inplace notebooks/*.ipynb
```

- [How to clear the Jupyter Notebook outputs automatically?](https://medium.com/somosfit/version-control-on-jupyter-notebooks-6b67a0cf12a3)
