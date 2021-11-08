# TOSCA workflow
![](https://github.com/mdelcorvo/TOSCA/blob/main/img/dag_tosca.png)

This is the graph (DAG) of the **TOSCA** (**T**umor **O**nly **S**omatic **CA**lling) workflow. 
Oval shapes are referred to data (input and intermediate files) while rectangles to processes. Raw input/output files are depicted as green while files independently downloadedby TOSCA are depicted as orange ovals.Redblocks are mandatory rules,while dashed lines and blue blocksare optional rules, controlled in the configuration file. By default only mandatory rules are executed.