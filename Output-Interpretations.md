## Result Folder structure

`Result` folder under current path(default) or output_folder set by user. A typical structure of `Result` is follows:

    Result
    ├── aligners
    │   └── star/bwa/hisat2/tophat2
    ├── peak_calling
    │   ├── macs2
    │   │   ├── macs2_A_group_A_normalized.bed
    │   │   └── ...
    │   ├── metpeak
    │   │   ├── metpeak_A_group_A_normalized.bed
    │   │   └── ...
    │   ├── meyer
    │   │   ├── meyer_A_group_A_normalized.bed
    │   │   └── ...
    │   └── matk
    │       ├── matk_A_group_A_normalized.bed
    │       └── ...
    ├── QC
    │   ├── fastp
    │   ├── fastqc
    │   ├── rseqc
    │   └── multiqc
    ├── samtools_sort
    │   └── sample_rename
    │       └── bam_for_resume
    └── result_arranged
        ├── annotation
        ├── diff_expression
        │   ├── htseq_count
        │   └── edgeR/deseq2
        ├── diffm6A
        ├── m6Aprediction
        ├── merged_bed
        ├── motif
        ├── quantification
        └── final_results