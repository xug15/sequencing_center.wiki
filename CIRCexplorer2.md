[home github](https://github.com/YangLab/CIRCexplorer2)  
[homepage](https://circexplorer2.readthedocs.io/en/latest/)  
[UCSC tools](http://hgdownload.soe.ucsc.edu/admin/exe/linux.x86_64/)  
[CIRCexplorer](http://yanglab.github.io/CIRCexplorer/)

## Format of back_spliced_junction.bed:

|Field	|Description|
| - | - |
|chrom	|Chromosome|
|start	|Start of fusion junction|
|end	|End of fusion junction|
|name	|Fusion id/Junction reads|
|score	|No meaning|
|strand	|No meaning|

## Note ref.txt
 is in the format (Gene Predictions and RefSeq Genes with Gene Names) below (see details in the example file)
|Field	|Description|
| - | - | 
|geneName	|Name of gene|
|isoformName	|Name of isoform|
|chrom	|Reference sequence|
|strand	|+ or - for strand|
|txStart	|Transcription start position|
|txEnd	|Transcription end position|
|cdsStart	|Coding region start|
|cdsEnd	|Coding region end|
|exonCount	|Number of exons|
|exonStarts	|Exon start positions|
|exonEnds	|Exon end positions|

hg19.fa is genome sequence in FASTA format.







