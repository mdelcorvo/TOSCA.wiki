# TOSCA workflow
![](https://github.com/mdelcorvo/TOSCA/blob/main/img/dag_tosca.png)

This is the graph of the **TOSCA** (**T**umor **O**nly **S**omatic **CA**lling) workflow. 
Oval shapes are referred to data (input and intermediate files) while rectangles to processes. Raw input/output files are depicted as green while files independently downloaded by TOSCA are depicted as orange ovals. Red blocks are mandatory rules, while dashed lines and blue blocks are optional rules, controlled in the configuration file (`config/config.yaml`). By default only mandatory rules are executed.

# Requirements
TOSCA requires snakemake and (optionally but recommended) conda. See the [snakemake manual](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html) and the [conda](https://docs.conda.io/projects/conda/en/latest/user-guide/install/linux.html) user guide for help with the installation.
We suggest to install conda first and then use it to install Snakemake with the following command: `conda install -c conda-forge -c bioconda snakemake=6.10.0 snakemake-wrapper-utils mamba`

# Using the TOSCA workflow
To use the TOSCA workflow on your own data, follow the steps outlined below carefully.
1. Clone this repository to your local machine and set the working directory to the cloned repository:
```
git clone https://github.com/mdelcorvo/TOSCA.git
cd TOSCA
```
2. [Prepare the input files](https://github.com/mdelcorvo/TOSCA/wiki/Prepare-the-input-files) 