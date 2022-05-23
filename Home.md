# Introduction
Durpi, short for durian fruit pipeline, is a series of scripts used to analyse genomic and transcriptomic data of the durian fruit, _durio zibethinus_. The pipeline is ran on the HPC cluster UPPMAX, and uses separate bash scripts for each of the available analysis softwares:
* FastQC
* MultiQC
* Canu
* BWA
* Pilon
* STAR
* Braker
* EggNOG
* HTSeq
* DESeq2
* Trinity
* MaSuRCA

UPPMAX uses the SLURM system, and as such up to two ways of running the analyses are provided. Every analysis features an .int script, which is designed to run the software in an interactive session using the source command, while the software which have longer execution times have an additional .sh scripts which will allow the analysis to be sbatched and ran in the background.

#Results
