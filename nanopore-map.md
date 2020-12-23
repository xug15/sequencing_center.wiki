We now use graphmap to align the different read sets to the reference, starting with the nanopore reads:

```sh
graphmap align --help
cd ~/workdir
mkdir ~/workdir/map_to_ref
graphmap align -r ~/workdir/data/Reference.fna -t 14 -C -d ~/workdir/basecall/basecall.fastq.gz -o ~/workdir/map_to_ref/nanopore.graphmap.sam >  ~/workdir/map_to_ref/nanopore.graphmap.sam.log 2>&1

```
graphmap [options] -r <reference_file> -d <reads_file> -o <output_sam_path>

For the illumina reads we will use another aligner, as this one is more suited for this kind of data. But before we can do so, we need to create an index structure on the reference:
```sh
bwa index ~/workdir/data/Reference.fna
bwa mem -t 14 ~/workdir/data/Reference.fna ~/workdir/data/illumina/Illumina_R1.fastq.gz ~/workdir/data/illumina/Illumina_R2.fastq.gz > ~/workdir/map_to_ref/illumina.bwa.sam
```
# Inferring error profiles using samtools
After mapping the reads on the reference Genome, we can infer various statistics as e.g., number of succesful aligned reads and bases, or number of mismatches and indels, and so on. For this you could easily use the tool collection samtools, which offers a range of simple CLI modules all operating on mapping output (SAM and BAM format). We will use the stats module now:
```sh
samtools stats -d -@ 14 ~/workdir/map_to_ref/nanopore.graphmap.sam > ~/workdir/map_to_ref/nanopore.graphmap.sam.stats
samtools stats -d -@ 14 ~/workdir/map_to_ref/illumina.bwa.sam > ~/workdir/map_to_ref/illumina.bwa.sam.stats

```
We can inspect these results now by simply view at the top 40 lines of the output:
```sh
head -n 40 ~/workdir/map_to_ref/nanopore.graphmap.sam.stats
head -n 40 ~/workdir/map_to_ref/illumina.bwa.sam.stats

```

# Enhanced mapping statistics
To get a more in depth info on the actual accuracy of the data at hand, including the genome coverage, we’re going to use a more comprehensive and interactive software comparable to FastQC which is called Qualimap.

First, we convert the SAM files into BAM format and sort them:
```sh
cd ~/workdir
samtools view -@ 4 -bS  ~/workdir/map_to_ref/nanopore.graphmap.sam | samtools sort - -@ 8 -o ~/workdir/map_to_ref/nanopore.graphmap.sorted.bam
samtools view -@ 4 -bS ~/workdir/map_to_ref/illumina.bwa.sam | samtools sort - -@ 8 -o ~/workdir/map_to_ref/illumina.bwa.sorted.bam
```
Then we can run qualimap on those BAM files now:
```sh
qualimap bamqc -bam ~/workdir/map_to_ref/nanopore.graphmap.sorted.bam -nw 5000 -nt 14 -c -outdir ~/workdir/map_to_ref/nanopore.graphmap
qualimap bamqc -bam ~/workdir/map_to_ref/illumina.bwa.sorted.bam -nw 5000 -nt 14 -c -outdir ~/workdir/map_to_ref/illumina.graphmap
```
Qualimap can also be run interactively.





