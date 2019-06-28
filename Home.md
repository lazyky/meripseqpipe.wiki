Welcome to the m6APipe wiki!
# Introduction
We developed a user-friendly, integrated analysis pipeline called m6APipe based on Nextflow, in order to analyze m6A-seq data. It integrated ten main functional modules including preprocessing, QC, read mapping, peak calling, merging peaks, differential methylation analysis, differential expression analysis, motif search, annotation, and data visualization. 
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