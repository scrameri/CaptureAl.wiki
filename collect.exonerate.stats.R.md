## Description
Collect exonerate statistics of a batch of samples, and write everything to a single file. This file serves as input for CaptureAl Step 4 (`filter.visual.assemblies.R`).

## Usage
```
collect.exonerate.stats.R <file> <directory> <string>
```

## Dependencies
```
# R packages
data.table
```


## Arguments
```
# Required
1) <sfile|CHR>:  path to sample file containing paths to mapping directories

# Optional [DEFAULT] (if one or more is given, they must be given in this order)
2) <dir|CHR>:    folder with subdirectories for each sample [DEFAULT: current directory ]
3) <suffix|CHR>: sample suffix present in <sfile> and absent in <dir> subdirectories  [DEFAULT: '']

```


## Details


## Value
Three tab-separated files:

- loci_stats.txt
```
- ID               Sample identifier.
- target           Target region identifier.
- locid            Sample_Target identifier.
- npassed          Number of contigs with PASSED alignment statistics.
- nfailed          Number of contigs with FAILED alignment statistics.
- ncontigs         Number of contigs with exonerate alignment.
- bestscore        Raw exonerate alingment score of best-matching contig.
- bestscore.norm   Normalized alingment score of best-matching contig (Raw exonerate score / target alignment length).
- bestlength       Lenght of best-matching contig.
- taln             Target alingment length (bp).
```

- loci_ranges.txt
```
- ID          Sample identifier.
- query       Contig identifier.
- qstart      Contig position in alignment start.
- qend        Contig position in alignment end.
- target      Target region identifier.
- tstart      Target position in alignment start.
- tend        Target position in alignment end.
- score       Raw exonerate alignment score.
- o1 - o20    20 columns with overlap information.
- locid       target.ID
- qaln        Alignment length in query.
- taln        Alignment length in target.
- score.norm  Normalized exonerate alignment score (raw exonerate alignment score / taln).
- ok          1 = alignment PASS ; 0 = alignment FAIL.
- order       Contig order, relative to target alignment starting position.
- start       Sequence (8 nt) at contig start.
- end         Sequence (8 nt) at contig end.
- qlen        Contig length.
- start2      Sequence (8 nt) at contig start of combined contig.
- end2        Sequence (8 nt) at contig end of combined contig.
- qlen2       Length of combined contig.
- spacer      Distance (bp) between two contigs.
- dir         Directionality. 1 = same directionality ; -1 = reverse complement.
```

- loci_contignumbers.txt
```
- ID        Sample identifier.
- 0         Number of target regions with 0 contigs with exonerate alignments to a target sequence.
- 1         Number of target regions with 1 contig with exonerate alignment to a target sequence.
- 2         Number of target regions with 2 contigs with exonerate alignment to the same target sequence.
- >=3       Number of target regions with >= 3 contigs with exonerate alignment to the same target sequence.
```


## Examples
```
collect.exonerate.stats.R samples.txt NovaSeq-run1_exonerate
```

