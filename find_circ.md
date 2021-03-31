

### Output format ###

The detected linear and circular candidate splice sites are printed to stdout. The first 6 columns are standard BED. The rest hold various 
quality metrics about the junction. Here is an overview:

| column | name | description |
|--------|------|-------------|
| 1  | chrom | chromosome/contig name |
| 2  | start | left splice site (zero-based) |
| 3  | end | right splice site (zero-based). |
|    |     | (Always: end > start. 5' 3' depends on strand) |
| 4  | name | (provisional) running number/name assigned to junction |
| 5  | n_reads | number of reads supporting the junction (BED 'score') |
| 6  | strand | genomic strand (+ or -) |
| 7  | n_uniq | number of *distinct* read sequences supporting the junction |
| 8  | uniq_bridges | number of reads with both anchors aligning uniquely |
| 9  | best_qual_left | alignment score margin of the best anchor alignment |
|    |                | supporting the left splice junction (`max=2 * anchor_length`) |
| 10 | best_qual_right | same for the right splice site |
| 11 | tissues | comma-separated, alphabetically sorted list of |
|    |           | tissues/samples with this junction |
| 12 |tiss_counts |  comma-separated list of corresponding read-counts |
| 13 | edits | number of mismatches in the anchor extension process |
| 14 | anchor_overlap | number of nucleotides the breakpoint resides within one anchor |
| 15 | breakpoints | number of alternative ways to break the read with flanking GT/AG | 
| 16 | signal | flanking dinucleotide splice signal (normally GT/AG) |
| 17 | strandmatch | 'MATCH', 'MISMATCH' or 'NA' for non-stranded analysis |
| 18 | category | list of keywords describing the junction. Useful for quick `grep` filtering |

The following list of keywords is assigned to splice sites by `find_circ.py` for easy filtering:
    
| keyword           | description |
|-------------------|-------------|
| LINEAR            | linear (mRNA) splice site, joining consecutive exons |
| CIRCULAR          | potential circRNA splice site. Exons are joint in reverse order. |
| UNAMBIGUOUS_BP    | demanding flanking GT/GA, only one way of splitting the spliced |
|                   | read was found (only one possible breakpoint within the read) |
| PERFECT_EXT       | The read sequence between the anchors aligned perfectly during the |
|                   | extension process. |
| GOOD_EXT          | The extension (see above) required not more than one mismatch or one |
|                   | nucleotide overlap with an anchor |
| OK_EXT            | The extension (see above) required not more than two mismatches or two |
|                   | nucleotides overlap with an anchor |
| ANCHOR_UNIQUE     | Unique anchor alignments have been found, supporting both sides |
|                   | of the junction. Unless `--halfunique` is used, this should be  |
|                   | true for all reported results. |
| CANONICAL         | splice sites are flanked by GT/AG. Unless `--noncanonical` is |
|                   | used, this should be true for all reported results. |
| NO_UNIQ_BRIDGES   | While both sides of the junction are individually supported by |
|                   | unique anchor alignments, there is not a single read, where both |
|                   | anchors align uniquely at the same time (bridging the junction). |
|                   | Unless `--report_nobridge` is used, this should never appear. |
| STRANDMATCH       | Only appears when `--stranded` is used and GT/AG were found in the |
|                   | correct orientation |