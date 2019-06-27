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
## Prebuilded conda environment
```
nextflow -c nextflow.config main.nf
```
## Run docker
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
