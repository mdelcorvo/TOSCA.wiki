Users are required to provide two types of input files for running the **TOSCA** workflow:

1. **metadata file**  – a _tab-delimited_  text  file  listing  the  name  of  the  tumor samples,  the  sequencing  technology  and  the paths to raw FASTQ data

| sample        | platform      |fq1     |fq2    |
| ------------- |:-------------:| :-----:|:-----:|
| Sample1       | ILLUMINA      | data/S1_1.fastq.gz |data/S1_2.fastq.gz |
| Sample2       | ILLUMINA      | data/S2_1.fastq.gz |data/S2_2.fastq.gz |
| Sample3       | ILLUMINA      | data/S3_1.fastq.gz |data/S3_2.fastq.gz |

 _OPTIONAL_  
 1.b **Nornal metadata file**  – a _tab-delimited_  text  file  listing  the  name  of  the  normal samples,  the  sequencing  technology  and  the paths to raw FASTQ data

| id            | platform      |fq1     |fq2    |
| ------------- |:-------------:| :-----:|:-----:|
| Normal1       | ILLUMINA      | data/N1_1.fastq.gz |data/N1_2.fastq.gz |
| Normal2       | ILLUMINA      | data/N2_1.fastq.gz |data/N2_2.fastq.gz |
| Normal3       | ILLUMINA      | data/N3_1.fastq.gz |data/N3_2.fastq.gz |

2. **configuration file**

The configuration file (`config/config.yaml`) contains all the paths to input, output and reference files and additional parameters to customize the pipeline and the performed tests. All of these need to be carefully specified in accordance with the specific experiment.

**Important**: ALL relative paths will be interpreted relative to the directory where the Snakefile is located. Alternatively, you can use absolute paths.

The following details, parameters and paths have to be adjusted for your specific experiment:

1. Information about the experiment:
* Path to **metafile**: specify the path to the metadata file described above with **RAW TUMOR** samples in the requested line (`meta:` ).
* Path to **output directory**:   specify the directory where to store all files in the requested line (`output:` ).
* **ncores**: sets the maximal number of cores to use for the tools that support multi-threading (e.g., FastQC, Trimmomatic, BWA, Mosdepth). Note that this is separate to the total number of cores that snakemake uses (via --cores argument); see Running the analysis for more details.

2. Reference annotation details: Specify the source of your reference files. Please be consistent with build and release versions and fill in:
* `build`: Genome build (`GRCh38 or GRCh37`)
* `snpEff` annotation build

3. BED file with `targeted primary regions` (_OPTIONAL_ BED file containing `baits coordinates` for PureCN tumor purity / ploidy estimation)

4. Information about the filtering preocess:
* `min_depth`: Minimum read depth to call a variant (100-250x suggested)
* `vaf`: Minimum variant allele frequency (5% suggested)

