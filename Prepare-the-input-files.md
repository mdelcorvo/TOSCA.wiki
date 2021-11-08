Users are required to provide two types of input files for running the **TOSCA** workflow:

1. **metadata file**  – a _tab-delimited_  text  file  listing  the  name  of  the  samples,  the  sequencing  technology  and  the paths to raw FASTQ data

| sample        | platform      |fq1     |fq2    |
| ------------- |:-------------:| :-----:|:-----:|
| Sample1       | ILLUMINA      | data/S1_1.fastq.gz |data/S1_2.fastq.gz |
| Sample2       | ILLUMINA      | data/S2_1.fastq.gz |data/S2_2.fastq.gz |
| Sample3       | ILLUMINA      | data/S3_1.fastq.gz |data/S3_2.fastq.gz |

2. **configuration file**

The configuration file (`config/config.yaml`) contains all the paths to input, output and reference files and additional parameters to customize the pipeline and the performed tests. All of these need to be carefully specified in accordance with the specific experiment.

**Important**: ALL relative paths will be interpreted relative to the directory where the Snakefile is located. Alternatively, you can use absolute paths.

The following details, parameters and paths have to be adjusted for your specific experiment:

1. Information about the experiment:
* Path to **metafile**: Specify the path to the metadata file with **RAW TUMOR** samples in the requested line (`meta:` ).
* Path to **output**:   Specify the directory where to store all files in the requested line (`output:` ).

**OPTIONAL**
* Path to **metafile**: Specify the path to the additional metadata file with **RAW NORMAL** samples in the requested line (`meta_N:` ).
* Path to **output**:   Specify the directory where to store all files resulting from `PureCN R package` analysis  for  tumor  purity  and  ploidy  estimation in the requested line (`normDB:` ).

