# Setting your own config
## Modify nextflow.config
Edit the nextflow.config, modify the aligners' index, genome file and analysis mode.
## Designfile
Edit the nextflow.config and define "readPaths", "aligners", "designfile", "comparefile" and correspondiente alignment index for recommend.
Designfile is just like the following table with a comma (,) separated, which is .csv suffix file.

| Sample_ID | input_FileName | ip_FileName | Group |
| --- | --- | --- | --- |
| H1A_Endo | A | B | group_Endo |
| H1A_ES | C | D | group_ES |
| H1B_Endo | E | F | group_Endo |
| H1B_ES | G | H | group_ES |

>Tips
>1. If your data is .fastq.gz suffix file, please add the parameter of gzip, just like "--gzip true".
>2. If your filename of data is "Hela_cell_input.fastq.gz", please write its filename as "Hela_cell_input".

### Sequence Data(.fastq)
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
### Aligned Data(.bam)
the bam data file name is just like the following text.
```
# single-end data file names
A.bam 
B.bam
```

## Comparefile
Comparefile is just like the following text which is a "\_vs\_" between two groups. 
>group_Endo_vs_group_ES

# Running
## conda environment
```
nextflow -c nextflow.config main.nf
```
## Run docker
```
nextflow -c nextflow.config main.nf -profile docker
```