## Description
Generate a consensus sequence for each alignment in parallel, taking taxon groups into account.

## Usage
```
get.group.consensus.sh -s <file> -d <directory> -m <numeric fraction> -b <numeric fraction> \
                       -a <string> -z <string> -t <positive integer> -gnv
```

## Dependencies
```
get.consensus.from.alignment.parallel.sh
create.multiconsensus.parallel.sh
align.multifastas.parallel.sh
```


## Arguments
```
# Required
-s                  File with names of samples in FIRST column and taxon group names in SECOND column.
                    These samples / taxon groups are considered during consensus calculation.
                    Header and tab separation expected. Additional columns are ignored.
-d                  Path to directory with alignments.

# Optional
-m   [0.05]         Minimum allele frequency to call a IUPAC ambiguity. Interpreted as 'minimum allele count' if >1.
-b    [0.5]         Minimum base frequency to return a consensus (major allele or IUPAC ambiguity) instead of a gap.
                    Interpreted as 'minimum base count' if >1.
-g  [false]         FLAG, if turned on, then '-' characters will be ignored during consensus calculation.
-n  [false]         FLAG, if turned on, then 'N' characters will be ignored during consensus calculation.
-a  [false]         Prefix in consensus sequence name. If no prefix is desired, use 'FALSE' instead of ''.
-z  [false]         Suffix in consensus sequence name. If no suffix is desired, use 'FALSE' instead of ''.
-v  [false]         FLAG, if turned on, the alignment consensus will be visualized as a PDF
                    (recommended for few alignments only).
-w     [15]         Width of output PDF file.
-h      [7]         Height of output PDF file.
-t      [4]         Number of parallel threads.
```

## Details
In a first step, consensus sequences are generated separately for each group. In a second step, the consensus sequences are aligned, and a consensus of consensuses is calculated as the final sequence.

## Value
An output directory with single consensus sequence FASTA files for every alignment, and a FASTA file containing all consensus sequences.

## Examples
```
# no gaps, no Ns, but with visualiztion
get.group.consensus.sh -s mapfile.dalbergia.txt -d mafft.63.2396.c0.5.d0.25.c0.4.n0.5 \
                       -m 1 -b 0.01 \
                       -z '.all.aln.etr.itr.cons' -t 20 -gnv
```
