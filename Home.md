# TOSCA workflow
![](https://github.com/mdelcorvo/TOSCA/blob/main/img/dag_tosca.png)

This is the graph of the **TOSCA** (**T**umor **O**nly **S**omatic **CA**lling) workflow. 
Oval shapes are referred to data (input and intermediate files) while rectangles to processes. Raw input/output files are depicted as green while files independently downloaded by TOSCA are depicted as orange ovals. Red blocks are mandatory rules, while dashed lines and blue blocks are optional rules, controlled in the configuration file (`config/config.yaml`). By default only mandatory rules are executed.

# Requirements
TOSDCA requires snakemake and (optionally but recommended) conda. See the [snakemake manual](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html) and the [conda](https://docs.conda.io/projects/conda/en/latest/user-guide/install/linux.html) user guide for help with the installation.