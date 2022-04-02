## Description
Filter samples and loci (target regions) with poor assembly results, taking taxon groups into account and using filtering thresholds informed by comprehensive visualizations.

## Usage
```
filter.visual.assemblies.sh -s  <file> -t <file> -r <file> \
			    -a <numeric fraction> -b <numeric fraction> -c <numeric fraction> \
             		    -d <positive integer> -e <positive numeric> -f <positive integer> \
        		    -g <numeric fraction> -h <positive numeric> -i <positive integer> \
       			    -p <numeric fraction>
```

## Dependencies
```
# R packages:
ggplot2
ape
grid
VennDiagramm
tidyr
```

## Arguments
```
# Required
-s         Path to samples file. Header and tab-separation expected.
          
           Sample IDs must be in the FIRST column. These must match (a subset of) sample names in the mapping 
           stats passed via -t.
          
           Group IDs can be specified in the SECOND column (if not specified, all 
           samples are assumed to constitute one group).
          
           The group ID is used to apply region filtering criteria d-i within all considered groups, to determine regions
           passing the filtering criteria in all groups.
          
           Samples that do not belong to any specified group (second column empty or 'NA') will be displayed in summary
           plots but will not be considerd during region filtering. 
          
           Additional columns are ignored.
          
          
-t         Path to assembly statistics. Header and tab-separation expected.

           Sample IDs must be in the FIRST column. Assembly statistics must be in the following columns as defined in
           filter.visual.coverages.R.
          
           Only assembly statistics of samples passed via -s will be used. A Warning or Stop is issued if there
           are mismatches.


-r         Path to region reference sequences. FASTA format expected. Used to correlate alignment stats with 
           reference sequence lengths and GC content.
          
           Only target regions passed via -t will be considered. A Warning or Stop is issued if there are mismatches.


# Optional [DEFAULT]
           # The first two filters take absolute thresholds and aim to remove poorly assembled samples or target regions:
-a  [0.3]  minimum fraction of regions with at least one contig in a sample (filters samples)
-b  [0.5]  minimum median contig length relative to target length 
-c  [0.3]  minimum fraction of samples with at least one contig in a region (filters target regions)

           # The next six filters set the thresholds...
-d    [1]  maximum number of non-zero (fragments combined) contigs in a target region
-e    [1]  minimum normalized EXONERATE alignment score
-f   [50]  minimum EXONERATE alignment length
-g  [0.2]  minimum alignment fraction (EXONERATE alignment length divided by target region length)
-h    [1]  minimum raw EXONERATE alignment score
-i    [1]  minimum contig length.

           # ... that need to be met in a specified fraction of samples in each considered taxon group:
-p  [0.9]  minimum fraction of samples in each taxon group that need to pass each filter in order to keep a certain target region.
```

## Details
The function can be executed several times using different threshold combinations. The output files will be different depending on the choice of filtering thresholds.

## Value
The following five files are produced each time the function is executed (assuming assuming default filters):
```
- taxa_kept-0.3-0.3-1-1-50-0.9.txt      List of kept samples.
- regions_kept-0.3-0.3-1-1-50-0.9.txt   List of kept target regions.
- regions_stats-0.3-0.3-1-1-50-0.9.txt  Assembly statistics merged with taxon groups
                                        and further statistics.
- regions_stats-0.3-0.3-1-1-50-0.9.pdf  Visualizations.
- regions_stats-0.3-0.3-1-1-50-0.9.log  Log file documenting the chosen parameters
                                        and their effects.
```


## Examples
```
filter.visual.assemblies.sh -s samples.mapfile.txt -t loci_stats.txt -r reference.fasta \
		            -a 0.3 -b 0.5 -c 0.3 -d  1 -e  1 -f 50 \
		            -g 0.2 -h   1 -i   1 \
                            -p 0.9
```
