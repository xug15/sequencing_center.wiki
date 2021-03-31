[home github](https://github.com/YangLab/CIRCexplorer2)  
[homepage](https://circexplorer2.readthedocs.io/en/latest/)  
[UCSC tools](http://hgdownload.soe.ucsc.edu/admin/exe/linux.x86_64/)  
[CIRCexplorer gitbook](http://yanglab.github.io/CIRCexplorer/)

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

## circularRNA_known.txt
See details in the example file

|Field|	Description|
|-|-|
|chrom	|Chromosome|
|start	|Start of junction|
|end	|End of junction|
|name	|Circular RNA/Junction reads|
|score	|Flag to indicate realignment of fusion junctions|
|strand	|+ or - for strand|
|thickStart	|No meaning|
|thickEnd	|No meaning|
|itemRgb	|0,0,0|
|exonCount	|Number of exons|
|exonSizes	|Exon sizes|
|exonOffsets	|Exon offsets|
|readNumber	|Number of junction reads|
|circType	|‘Yes’ for ciRNA, and ‘No’ for circRNA (before 1.1.0); ‘circRNA’ or ‘ciRNA’ (after 1.1.1)|
|geneName	|Name of gene|
|isoformName	|Name of isoform|
|exonIndex/intronIndex	|Index (start from 1) of exon (for circRNA) or intron (for ciRNA) in given isoform (newly added in 1.1.6)|
|flankIntron	|Left intron/Right intron|









