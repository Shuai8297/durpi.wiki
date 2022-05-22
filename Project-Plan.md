# Impact Goal
The project aims to develop the framework needed to publish the genome of the Durian fruit, *Durio zibethinus*, as well as the differential genome expression between vegetative parts and other cultivars.
# Project Goal
In this project, we aim to implement a pipeline in python which will process both genomic and transcriptomic data. The pipeline will sample, trim and filter the quality of PacBio and Illumina reads. It will perform hybrid long- and short-read de novo assembly and evaluate its quality. It will also perform structural and functional gene annotation. While the pipeline will be implemented to handle whole genome sequence data, only a subset of the *Durio zibethinus* genome will be used to validate the project. Furthermore, the pipeline will also analyze differential gene expression using cDNA Illumina reads. This will be considered the minimum viable product and will be completed by the 18th of May. If time allows, the pipeline will be expanded to handle the assembly of transcriptomic data and possibly further analytic comparisons of the transcriptomes.
# Sequence Data
## Genomic Data

The project will use FASTQ reads corresponding to three previously assembled scaffolds originating from two sequencing runs:
- SRR6037732

  PacBio single molecule long reads, ~153x coverage
- SRR6058604

  Illumina HiSeq 2500 100-200 bp paired-end short reads, ~202x coverage
## Transcriptomic Data
- Missing data :(

# Computation
Computation will be performed on Snowy, a high performance computing cluster and part of UPPMAX. Project members will connect to a Rackham login node through SSH and open interactive sessions or submit batch jobs through SLURM. All the third-party programs used in the pipeline are installed by UPPMAX administrators and loaded into the working environment using the lmod module system. The majority of these are included in the bioinfo-tools module. The number of cores allocated will reflect the program used and memory allocation may be increased as needed in order to reduce the running time of the analyses.
## Analyses
![durpi_pipeline drawio (1)](https://user-images.githubusercontent.com/35156235/169671975-fbe33045-e9f1-4a7e-9d76-0cfc24b4aaa9.png)

# Data Management
## File Organization
In order to maintain a orderly structure of the project assets, there will be four main directories. Softlinks to the raw data, which is hosted outside of the project directory due to storage capacity constraints, are stored in the read only raw_data directory. Intermediate result files are stored in the int_res directory using compressed file formats such as tar, gz, bam, cram, etc, in order to avoid running out of storage space. Old runs which are unneeded may also be manually be discarded. The error and output logs of the whole pipeline as well as the desired output files are stored separately in the results folder for uncluttered access. Lastly there is the script directory, where the main and auxiliary pipeline scripts are stored.
```
durpi
│   README.md
│   .git
│   .gitignore
└───raw_data dr-xr-x---
│   │
│   └───illumina_data (softlink)
│   |   │   i1_scaffold.fq.gz
│   │   |   i2_scaffold.fq.gz
│   │
│   └───pacbio_data (softlink)
|   │   │   pb_scaffold.fq.gz 
|   │   
│   └───transcriptomes (softlink)
│   │   │
│   │   └───trimmed
│   │   │   │   t_scaffold.fq.gz
│   │   │
|   │   └───untrimmed
│   │   │   │   u_scaffold.fq.gz
│   │   │
└───int_res drwx-rx---
│   │   intermediate_result.vcf
│   │   data.csv
│   
└───results drwx-rx---
│   │   29_mar_1458_batchname.log
│   │   batchname.fa
│   
└───scripts drwx-rx---
    │   durpi.py
    │   plots.R
```
## Source control
For this project git will be used as source control and a repository will be set up both on personal computers with access to IDEs as well as on UPPMAX. In order to synchronize between the two, a remote repository will be hosted on GitHub. Due to the large size of the raw and intermediary files, all but the scripts folder will be added to the gitignore configuration file. For local debugging, simple mock data will be used and for retrieving results, members will manually scp what is needed. 

# Timeline
The project has a final deadline on the 18th of May and a few milestones which are required to be completed on set days before that. The preliminary planning of the project schedule is as follows:
![durpi_gant drawio](https://user-images.githubusercontent.com/35156235/160627704-4f6bef73-8fb2-486c-a254-fa12ed9bf0bd.png)

