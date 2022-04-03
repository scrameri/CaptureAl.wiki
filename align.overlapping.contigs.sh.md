## Description
Align contigs of two or more physically overlapping target regions and generate an alignment of merged supercontigs.

## Usage
```
align.overlapping.contigs.sh -l <file> -c <directory> -m <string> -t <positive integer>
```

## Dependencies
```
mafft
awk
get.overlap.consensus.R
```


## Arguments
```
# Required
-l                 Path with list of target regions to be merged.
                   Usually the output of `find.overlapping.alignments.R`,
                   which produces a file ending in '.blast.filtered.list'.
-c                 Path to directory with multifasta files, containing FASTA files with unaligned contigs.

# Optional
-m  ['localpair']  Alignment model. Passed on to mafft.
-x  ['']           Prefix of sequence name in input file (-l option) but missing in multifasta sequence names.
-y  ['']           Suffix of sequence name in input file (-l option) but missing in multifasta sequence names.
-t  [4]            Number of parallel threads.
```

## Details


## Value
This script creates an output directory of the form 'mafft.overlapping.${N}', where `${N}` is the number of overlapping alignments passed with `-l`.

The output directory contains the merged alignment as well as merging statistics and a visualization of the merging process. These can be used to judge whether target regions were correctly merged.

## Examples
```
align.overlapping.contigs.sh -l consensus.blast.filtered.list -c multifasta.63.2396 -m 'localpair' -t 20
```
