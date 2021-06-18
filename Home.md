
# MeRIPseqPipe
**MeRIP-seq analysis pipeline**
[![Nextflow](https://img.shields.io/badge/nextflow-%E2%89%A50.32.0-brightgreen.svg)](https://www.nextflow.io/)
![Singularity Container available](https://img.shields.io/badge/singularity-available-7E4C74.svg)
## Introduction
The pipeline is built using [Nextflow](https://www.nextflow.io), a workflow tool to run tasks across multiple compute infrastructures in a very portable manner. It comes with docker/singularity containers making installation trivial and results highly reproducible. 
N6-methyladenosine (m6A) is the most prevalent modification in the mRNA of many eukaryotic species, including yeast, plants, flies, and mammals. In order to analyze m6A-seq data, we developed a user-friendly, integrated analysis pipeline called MeRIPseqPipe based on Nextflow. It integrated ten main functional modules including data preprocessing, quality control, read mapping, peak calling, peak merging, motif searching, peak annotation,differential methylation analysis, differential expression analysis, and data visualization. 

## MeRIPseqPipe: Documentation

The MeRIPseqPipe documentation is split into the following files:

1. [Installation](https://nf-co.re/usage/installation)
2. Pipeline configuration
    * [Local installation](https://nf-co.re/usage/local_installation)
    * [Adding your own system config](https://nf-co.re/usage/adding_own_config)
    * [Reference genomes](https://nf-co.re/usage/reference_genomes)
3. [Running the pipeline](usage.md)
4. [Output and how to interpret the results](output.md)
5. [Troubleshooting](https://nf-co.re/usage/troubleshooting)

## Dependencies
* Softwares
  * [Fastqc](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/)
  * [Fastp](https://github.com/OpenGene/fastp)
  * [RSeQC](http://rseqc.sourceforge.net/)
  * [MultiQC](https://multiqc.info/)
  * [STAR](https://github.com/alexdobin/STAR)
  * [BWA](https://github.com/lh3/bwa)
  * [TopHat](https://ccb.jhu.edu/software/tophat/)
  * [HISAT2](https://ccb.jhu.edu/software/hisat2/)
  * [Bowtie2](https://github.com/BenLangmead/bowtie2)
  * [samtools](http://www.htslib.org/)
  * [MeTPeak](https://github.com/compgenomics/MeTPeak)
  * [MATK](http://matk.renlab.org)
  * [Meyer]()
  * [MACS2](https://github.com/taoliu/MACS)
  * [BEDtools](https://bedtools.readthedocs.io/en/latest/index.html)
  * [RobustRankAggreg](https://cran.r-project.org/web/packages/RobustRankAggreg/index.html)
  * [MeTDiff](https://github.com/compgenomics/MeTDiff)
  * [QNB](https://cran.r-project.org/src/contrib/Archive/QNB/)
  * [htseq](https://github.com/simon-anders/htseq)
  * [deseq2](http://bioconductor.org/packages/DESeq2/)
  * [edgeR](http://bioconductor.org/packages/edgeR/)
  * [cufflinks](http://cole-trapnell-lab.github.io/cufflinks/)
  * Several R packages for downstream analysis.

