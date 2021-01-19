## HPC Instructions

These instructions assume that Anaconda is already installed (or can be loaded using `module load`). 

Create a new conda environment:

```
conda create --name R_env
```

Install the following:

```
conda install -c r r-tidyverse
conda install -c conda-forge r-biocmanager
conda install -c conda-forge r-devtools
```

Activate the environment using `source R_env`, and type `R` to start R. 

Because the BiocManager may be out of date, use the command `BiocManager::valid()` and copy and paste the command it outputs in order to get the packages to be valid. This may take a while. 





