# Assembly
We are going to create an assembly with canu and evaluate it with a mapping to the reference genome and with quast.

* Assembly with canu  
* Assembly evaluation with QUAST  
* Assembly Graph inspection with bandage  
* Quality control by mapping  
 
# canu  
## Generate corrected reads
The correction stage selects the best overlaps to use for correction, estimates corrected read lengths, and generates corrected reads:
```sh
canu -correct -d ~/workdir/correct_small -p assembly genomeSize=3m useGrid=false -nanopore-raw ~/workdir/basecall_small/basecall.fastq.gz
```
It is also possible to run multiple correction rounds to eliminate errors. This has been done on a S. cerevisae dataset in the canu publication. We will not do this in this course due to time limitations, but a script to do this, would look like this:
```sh
COUNT=0
 NAME=input.fasta
 for i in `seq 1 10`; do
 canu -correct -p asm -d round$i \
 corOutCoverage=500 corMinCoverage=0 corMhapSensitivity=high \
 genomeSize=12.1m -nanopore-raw $NAME
 NAME="round$i/asm.correctedReads.fasta.gz"
 COUNT=`expr $COUNT + 1`
 done

 canu -p asm -d asm genomeSize=12.1m -nanopore-corrected $NAME utgGraphDeviation=50
batOptions=”-ca 500 -cp 50”
done
```
## Generate and assemble trimmed reads
The trimming stage identifies unsupported regions in the input and trims or splits reads to their longest supported range. The assembly stage makes a final pass to identify sequencing errors; constructs the best overlap graph (BOG); and outputs contigs, an assembly graph, and summary statistics:
```sh
canu -trim-assemble -d ~/workdir/assembly_small -p assembly genomeSize=2M useGrid=false -nanopore-corrected ~/workdir/correct_small/assembly.correctedReads.fasta.gz
```
After that is done, inspect the results. We can get a quick view on the number of generated contigs with:
```sh
grep '>' ~/workdir/assembly_small/assembly.contigs.fasta
```
If there is time, we start the actual assembly with all data now:
```sh
Group 1:
canu -d ~/workdir/assembly -p assembly "genomeSize=4.3M" useGrid=false -nanopore-raw ~/workdir/basecall/basecall_trimmed.fastq.gz
Group 2:
canu -d ~/workdir/assembly -p assembly "genomeSize=6.8M" useGrid=false -nanopore-raw ~/workdir/basecall/basecall_trimmed.fastq.gz
```
Otherwise, copy the precomputed assembly with the complete dataset into your working directory:
```sh
cp -r ~/workdir/results/assembly/ ~/workdir/
```
and have a quick look on the number of contigs:
```sh
grep '>' ~/workdir/assembly/assembly.contigs.fasta
```
References
[Canu](https://github.com/marbl/canu)

# Assembly evaluation with QUAST
QUAST stands for QUality ASsessment Tool. The tool evaluates genome assemblies by computing various metrics. You can find all project news and the latest version of the tool at sourceforge. QUAST utilizes MUMmer, GeneMarkS, GeneMark-ES, GlimmerHMM, and GAGE.

To call quast.py we have to provide a reference genome and one or more assemblies. We are giving both, our assembly with the reduced dataset as well as our assembly with the complete dataset as input. For comparison, we also include an Illumina assembly which has been precomputed with spades. The reference is usually not available, of course:
```sh
quast.py -t 14 -o ~/workdir/quast_canu_assembly -R ~/workdir/data/Reference.fna ~/workdir/assembly/assembly.contigs.fasta ~/workdir/results/assembly_untrimmed/assembly.contigs.fasta ~/workdir/assembly_small/assembly.contigs.fasta ~/workdir/results/illumina_assembly/contigs.fasta
```
QUAST generates HTML reports including a number of interactive graphics. To access these reports, open them using a file browser.

References
[quast](http://sourceforge.net/projects/quast)

# Assembly Graph inspection with bandage
Bandage is a program for visualising de novo assembly graphs. By displaying connections which are not present in the contigs file, Bandage opens up new possibilities for analysing de novo assemblies.

You can start Bandage with:
```sh
Bandage
```
and load the following file:
```sh
~/workdir/assembly/assembly.contigs.gfa
```
and click on “Draw Graph” This is the assembly graph of our Nanopore Assembly. You can BLAST your contigs vs each other to identify further assembly problems by clicking “Create/View BLAST search”.

Compare this graph to a graph computed with Illumina data:
```sh
~/workdir/assembly/assembly_graph_with_scaffolds.gfa
```
References
[Bandage](https://rrwick.github.io/Bandage/)

