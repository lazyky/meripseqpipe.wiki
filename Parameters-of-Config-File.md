# Parameters of Config File
The typical command for running the pipeline is as follows:
```
nextflow path/to/m6APipe/main.nf --readPaths path/to/datapath --designfile path/to/designfile --comparefile path/to/comparefile -profile standard,docker 
```
As you can see, you can use the parameter like the above command "--fasta path/to/fasta_file" 

| Mandatory arguments|  |
| --- | --- |
| readPaths | Path to input data (must be surrounded with quotes) |
| genome  | Name of iGenomes reference |
| designfile  | Path to file of designfile ( format: Sample_ID,input_FileName,ip_FileName,Group ) |
| fasta  | Path to genome sequence file ( .fa ) |
| gtf | Path to genome annotation file ( .gtf ) |
| gzip | Boolean value ( true/false ) : True means your data is gzip compressed ( .gz ) while false is not |
| singleEnd  | Specifies that the input is single end reads |
| stranded | Specifies that the input is strand specific ( yes/no/reverse ), defalut is 'no' |
| aligners | star/bwa/tophat2/hisat2/none (must be surrounded with quotes) 'none' means input file is BAM file and skip alignment |
| peakCalling_mode  | "group" OR "independence" ( Group means that there are biological replicates in function of PeakCalling, while independence means no biological replicate) |
| methylation_analysis_mode | "MATK" OR "QNB" OR "Wilcox-test" OR "MeTDiff" |



| Options|  |
| --- | --- |
| tophat2_index | Path to tophat2 index, eg. "path/to/Tophat2Index/\*" |
| hisat2_index  | Path to hisat2 index, eg. "path/to/Hisat2Index/\*" |
| bwa_index  | Path to bwa index, eg. "path/to/BwaIndex/\*" |
| star_index | Path to star index, eg. "path/to/StarIndex/" |
| skip_qc | Skip all QC steps   |
| skip_expression | Skip all differential expression analysis steps |
| skip_peakCalling  | Skip all Peak Calling steps |
| skip_diffpeakCalling | Skip all Differential methylation analysis |

| Other options|  |
| --- | --- |
| outdir | The output directory where the results will be saved, defalut = $baseDir/results |
| email  | Set this parameter to your e-mail address to get a summary e-mail with details of the run sent to you when the workflow exits |
| skip_fastqc  | Skip FastQC |
| skip_fastp | Skip Fastp |
| skip_rseqc | Skip RSeQC   |
| skip_createbigwig | Skip generating bigwig file for genebody coverage  |
| skip_genebody_coverage | Skip calculating genebody coverage  |
| skip_metpeak  | Skip MeTPeak's process of Peak Calling steps |
| skip_macs2 | Skip MACS2's process of Peak Calling steps
| skip_matk  | Skip MATK's process of Peak Calling steps |
| skip_meyer | Skip Meyer's process of Peak Calling steps|
| skip_cufflinks | Skip the cufflinks process of differential expression analysis steps |
| skip_edger  | Skip the EdgeR process of differential expression analysis steps |
| skip_deseq2 | Skip the DESeq2 process of differential expression analysis steps |

