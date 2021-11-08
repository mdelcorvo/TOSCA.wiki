Users are required to provide two types of input files for running the **TOSCA** workflow:

1. **metadata file**  – a _tab-delimited_  text  file  listing  the  name  of  the  samples,  the  sequencing  technology  and  the paths to raw FASTQ data

| sample        | platform      |fq1     |fq2    |
| ------------- |:-------------:| :-----:|:-----:|
| Sample1       | ILLUMINA      | data/S1_1.fastq.gz |data/S1_2.fastq.gz |
| Sample2       | ILLUMINA      | data/S2_1.fastq.gz |data/S2_2.fastq.gz |
| Sample3       | ILLUMINA      | data/S3_1.fastq.gz |data/S3_2.fastq.gz |

2. **configuration file**