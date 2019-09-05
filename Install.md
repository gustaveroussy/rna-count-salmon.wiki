The [rna-count-salmon](https://github.com/gustaveroussy/rna-count-salmon) pipeline is a [SnakemakeWorkflow](https://github.com/snakemake-workflows), it relies on the very same pre-requisits as [Snakemake](https://snakemake.readthedocs.io/) itself.

Testing and reporting behaviors requires few more dependencies.

## 1. Install conda

In order to install conda, please follow the guide lines described on the official [Conda web-page](https://docs.continuum.io/anaconda/install/).

This will likely be:

```{sh}
# Conda pre-requisites
apt-get install libgl1-mesa-glx libegl1-mesa libxrandr2 libxrandr2 libxss1 libxcursor1 libxcomposite1 libasound2 libxi6 libxtst6

# Download latest conda installer
wget https://repo.anaconda.com/archive/Anaconda3-2019.03-Linux-x86_64.sh

# Run the installer
bash ~/Downloads/Anaconda3-2019.03-Linux-x86_64.sh
```

## 2. Install Snakemake pre-requisites within Conda

We are going to use Python 3.7. No other options. Forget about python 2.7, it will be dropped out of support before 2020'. In [rna-count-salmon](https://github.com/gustaveroussy/rna-count-salmon), we use [formatted strings](https://docs.python.org/3/library/stdtypes.html#printf-style-string-formatting) available at python 3.6. It is not excluded that further development will include python 3.7 exclusive behaviors. Go for latest python !

A [yaml]() description of all dependencies is embedded with this work flow under `envs/workflow.yaml`. Install all dependencies with:

```{sh}
conda env create --file envs/workflow.yaml
```

In which `python`, `datrie`, `snakemake`, `pandas` and `git` are non-optional and essential. `Pytest`, is used to perform unit-testing. Finally, `jinja2`, `pygraphviz`, `flask`, `openssl`, `zlib`, and `networkx` are here to handle dynamic snakemake's reporting.

Every single time you will use this pipeline, you have to activate that conda environment. The activation command will not be repeated everywhere in this wiki, so please, don't forget it!

## 3. Clone this workflow

The final step to use this workflow is to clone it to your computer. This can be easily done with git (which you have installed in your virtual environment few seconds ago!

Here we go:

```{sh}
git clone https://github.com/gustaveroussy/rna-count-salmon.git
```

---

Everything is installed. Please, see the next page about [configurations](https://github.com/gustaveroussy/rna-count-salmon/wiki/Configuration) before running. You can also see our [test](https://github.com/gustaveroussy/rna-count-salmon/wiki/Testing) page if you want to test the [rna-count-salmon](https://github.com/tdayris/rna-count-salmon) pipeline.
