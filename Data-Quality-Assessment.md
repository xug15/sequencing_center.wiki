# Data Quality Assessment
In the following, we will assess the data quality by looking at the sequencing effort, the raw reads and the data quality as reported by the sequencing instrument (using MinIONQC and FastQC) as well as inferring the actual data quality by aligning the reads to the reference genome (read mapping).

* MinIONQC  
* FastQC  
* Generating Error Profiles  

## MinIONQC
Complete manual can be looked up at: https://github.com/roblanf/minion_qc
```sh
Rscript ~/MinIONQC.R --help
Usage: /home/ubuntu/MinIONQC.R [options]
cd ~/workdir
mkdir -p ~/workdir/MinIONQC
Rscript ~/MinIONQC.R -i basecall -q 12 -o MinIONQC -p 14
```
Options:
-h, --help	Show this help message and exit
-i INPUT, --input=INPUT
 	Input file or directory (required). Either a full path to a sequence_summary.txt file, or a full path to a directory containing one or more such files. In the latter case the directory is searched recursively.
-o OUTPUTDIRECTORY, --outputdirectory=OUTPUTDIRECTORY
 	Output directory (optional, default is the same as the input directory). If a single sequencing_summary.txt file is passed as input, then the output directory will contain just the plots associated with that file. If a directory containing more than one sequencing_summary.txt files is passed as input, then the plots will be put into sub-directories that have the same names as the parent directories of each sequencing_summary.txt file
-q QSCORE_CUTOFF, --qscore_cutoff=QSCORE_CUTOFF
 	The cutoff value for the mean Q score of a read (default 7). Used to create separate plots for reads above and below this threshold
-p PROCESSORS, --processors=PROCESSORS
 	Number of processors to use for the anlaysis (default 1). Only helps when you are analysing more than one sequencing_summary.txt file at a time
-s SMALLFIGURES, --smallfigures=SMALLFIGURES
 	TRUE or FALSE (the default). When true, MinIONQC will output smaller figures, e.g. suita



