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

## FastQC  
```sh
fastqc -t 14 -o ~/workdir/fastqc/nanopore_fastqc ~/workdir/basecall/basecall.fastq.gz
```


