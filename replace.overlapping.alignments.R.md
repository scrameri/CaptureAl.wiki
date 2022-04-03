## Description
Replace two or more (trimmed) overlapping alignments with a corresponding single merged (trimmed) alignment.

## Usage
```
replace.overlapping.alignments.R <directory> <directory> <file>
```

## Dependencies
```

```


## Arguments
```
# Required
1) <alndir|CHR>:     Path to directory with overlapping alignments (FASTA) to be replaced
                     (mafft.NIND.NLOC.Y).
2) <mrgdir|CHR>:     Path to directory with corresponding merged (and filtered) alignments (FASTA)
                     'mafft.overlapping.X.Y').
3) <mrglist|CHR>:    Path to overlapping loci list
                     ('mafft.NIND.NLOC.Y.consZ.vs.self.blast.filtered.list').
       
# Optional
4) <revert|BOOLEAN>: If TRUE, will revert any previous filtering applied [DEFAULT: TRUE]
```

## Details
This script replaces overlapping alignments in the first directory with filtered merged alignments in the
second directory.

## Value
A subdirectory where the two or more (trimmed) overlapping alignments are placed, in exchange for a single (trimmed) merged alignment.

## Examples
```
replace.overlapping.alignments.R mafft.63.2396.c0.5.d0.25.c0.4.n0.5 mafft.overlapping.15 consensus.blast.filtered.list
```
