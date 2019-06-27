Welcome to the m6APipe wiki!
# Introduction
We developed a user-friendly, integrated analysis pipeline called m6APipe based on Nextflow, in order to analyze m6A-seq data. It integrated ten main functional modules including preprocessing, QC, read mapping, peak calling, merging peaks, differential methylation analysis, differential expression analysis, motif search, annotation, and data visualization. 

# Installation
## Conda
```
git clone https://github.com/kingzhuky/m6APipe.git && \
cd m6APipe && \
conda env create -f environment.yml
```
Waiting for the conda environment of m6APipe to be built.
### Install MATK
```
wget http://matk.renlab.org/download/MATK-1.0.jar
```
### Install QNB
```
wget https://cran.r-project.org/src/contrib/Archive/QNB/QNB_1.1.11.tar.gz && \
    R CMD INSTALL QNB_1.1.11.tar.gz && \
    rm QNB_1.1.11.tar.gz
```
### Install MeTDiff
```
git clone https://github.com/compgenomics/MeTDiff.git && \
    R CMD build MeTDiff/ && \
    R CMD INSTALL MeTDiff_1.0.tar.gz && \
    rm -rf MeTDiff*
```
### install MeTPeak
```
git clone https://github.com/compgenomics/MeTPeak.git && \
    R CMD build MeTPeak/ && \
    R CMD INSTALL MeTPeak_1.0.0.tar.gz && \
    rm -rf MeTPeak*
```
## Docker
```
docker pull ninomoriaty/m6apipe
```
# Usage
## Setting your own config
Edit the nextflow.config and define "readPaths", "aligners", "designfile", "comparefile" and correspondiente alignment index for recommend.
Designfile is just like the following table with a comma separated. 

| Sample_ID | input_FileName | ip_FileName | Group |
| --- | --- | --- | --- |
| H1A_Endo | A | B | group_Endo |
| H1A_ES | C | D | group_ES |
| H1B_Endo | E | F | group_Endo |
| H1B_ES | G | H | group_ES |

Comparefile is just like the following text which is a "\_vs\_" between two groups. 
>group_Endo_vs_group_ES

While your data is paired-end, you need to make the file name format, just like "A_R1.fastq[.gz]" or  "A_1.fastq[.gz]".( A is the file name, like the above table's input_FileName ) 
For example, your paired-end data file name is the following text if your designfile is the above table.
```
# paired-end data file names
A_R1.fastq 
A_R2.fastq 
B_R1.fastq
B_R2.fastq
------  OR  -------
A_1.fastq 
A_2.fastq 
B_1.fastq
B_2.fastq
```

And then the single-end data file name is just like the following text.
```
# single-end data file names
A.fastq 
B.fastq
```
## Running
### Prebuilded conda environment
```
nextflow -c nextflow.config main.nf
```
### Run docker
```
nextflow -c nextflow.config main.nf -profile docker
```
# m6APipe Workflow
## Pipeline Steps
m6APipe allows you to run pipelines skip the tools by your params.
You can skip the tools by using `--skip_ToolsName` or not(default).

| Step                                    | Pipeline                        | Pipeline(skip_mode)             |
|-----------------------------------------|---------------------------------|---------------------------------|
| Raw Data QC                             | Fastp, FastQC                   |---------------------------------|
| Reads Mapping                           | star, bwa, tophat, hisat2       |------  --aligners "star"  ------|
| Sort BAM file AND Post-alignment QC     | samtools, RSeQC                 |---------------------------------|
| Peak Calling                            | MeTPeak, MACS2, MATK, meyer     |---  --skip_peakCalling true  ---|
| Combines Peaks information              | RobustRankAggreg, BEDtools      |---------------------------------|
| Methylation analysis                    | MeTDiff, QNB, MATK, Wilcox-test |-  --skip_diffpeakCalling true  -|
| Expression analysis                     | htseq, deseq2, edgeR, cufflinks |---  --skip_expressiion true  ---|
