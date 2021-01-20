## HPC Instructions

These instructions assume that Anaconda is already installed (or can be loaded using `module load`). 

Create a new conda environment:

```
conda create --name R_env
```

Install the following:

```
conda install r-essentials r-base
conda install -c conda-forge r-devtools
conda install -c conda-forge r-biocmanager
```

Going in this order ensures that the version of R is 3.6+. To check R version, type `R --version`. 

Activate the environment using `source R_env`, and type `R` to start R. 

Because the BiocManager may be out of date, use the command `BiocManager::valid()` and copy and paste the command it outputs in order to get the packages to be valid. This may take a while. 

R can now be used as normal. Note, if packages installed using `install_github` gives the following error:

```
> install_github("satijalab/Seurat", ref="develop")
Using GitHub PAT from envvar GITHUB_PAT
Downloading GitHub repo StatsWithR/statsr@master
from URL
Installation failed: Bad credentials (401)
```

This can be resolved by unsetting the envvar GITHUB_PAT by using this command: `Sys.unsetenv("GITHUB_PAT")`, see [ref](https://github.com/r-lib/devtools/issues/1566). 



