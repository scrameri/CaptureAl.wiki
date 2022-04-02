## Description
[exonerate](https://www.ebi.ac.uk/about/vertebrate-genomics/software/exonerate-manual)

## Usage
```
select.best.contigs.per.locus.sh -s <file> -l <file> -r <file> -d <directory> -t <positive integer>
```

## Dependencies
```
exonerate
extract.all.fasta.seqs.R
```


## Arguments
```
# Required
-s                      Path to file with sample names (without header or '>').
-l                      Path to file with locus (target regions) names (without header or '>').
-r                      Path to FASTA file with reference sequences. These will be used as targets by exonerate.
-d                      Path to input directory with assembled contigs. This directory should have sample subdirectories.

# Optional [DEFAULT]
-c  [see details]       String with regular expression (regex) stating the path from the input directory to the contigs.
                        Use 'SAMPLE' and 'LOCUS' as wildcards. See Details.
-g  [off]               FLAG, if given, will NOT write query and target ranges to .exonerate output> [DEFAULT: flag off]
-m  ['affine:local']    Alignment model used by exonerate [DEFAULT: `affine:local`].
                        Choose between 'affine:local', 'affine:global', or 'affine:bestfit', see exonerate manual.
-t  [15]                Number of samples processed in parallel.
```


## Details
# Path from input directory to contigs FASTA file
-c          The default setting assumes the following file naming convention, which should find the contigs when these
            were assembled using `extract.readpairs.sh` and `run.dipspades.sh`:

            `SAMPLE.dipspades/extracted_reads_SAMPLE.fastq.LOCUS.ids.spades/dipspades/consensus_contigs.fasta`

            The string should describe the path from the input directry to the FASTA file with assembled contigs, for
            each sample and each locus (there should be a FASTA file for each combination of sample and locus).

            The strings <SAMPLE> and <LOCUS> can be used as wildcards for sample and locus names in the path.

# EXONERATE gapped alignment options (from https://www.ebi.ac.uk/about/vertebrate-genomics/software/exonerate-manual)
-m          affine:global
            
            This performs gapped global alignment, similar to the Needleman-Wunsch algorithm, except with affine
            gaps. Global alignment requires that both the sequences in their entirety are included in the alignment.

            affine:bestfit

            This performs a best fit or best location alignment of the query onto the target sequence.
            The entire query sequence will be included in the alignment, but only the best location for its
            alignment on the target sequence.

            affine:local
               
            This is local alignment with affine gaps, similar to the Smith-Waterman-Gotoh algorithm. A general-purpose
            alignment algorithm. As this is local alignment, any subsequence of the query and target sequence may appear
            in the alignment.

## Value
An output directory with a subdirectory for each sample, each containing a FASTA file for each locus, with the selected contig,
and exonerate alignment statistics.


## Examples
```
select.best.contigs.per.locus.sh -s samples.txt -l loci.txt -r reference.fasta -d NovaSeq-run1_assemblies -t 20
```
