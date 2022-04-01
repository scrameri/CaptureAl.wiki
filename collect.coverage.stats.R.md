## Description
Re-collect coverage statistics after capping BAM files for maximum coverage.

## Usage
```
collect.coverage.stats.R <file> <positive integer> <positive integer> <directory>
```

## Dependencies
```
# R packages:
ggplot2
tidyr
```


## Arguments
```
# Required
1) <sfile|CHR>:  path to sample file containing paths to sample directories with mapping results. No header expected. ;

# Optional [DEFAULT] (if one or more arguments are passed, they must be passed in this order)
2) <Q|NUM>:      mapping quality threshold. Will look for SAMPLE.Q${Q}.coverage.txt [DEFAULT: 10]
3) <maxcov|NUM>: maximum coverage threshold. Will look for SAMPLE.Q${Q}.nodup.cov${maxcov}.coverage.txt [DEFAULT: 500]
4) <dir|CHR>:    folder with subdirectories for each sample [DEFAULT: current directory ]
```

## Details
The function can be executed several times for various sevels of ${Q} and ${maxcov}, which produces separate output files.

## Value
Two files are written:
```
- coverage_stats.Q${Q}.txt                      Collected coverage statistics of all samples.
- coverage_stats.Q${Q}.nodup.cov${maxcov}.txt   Collected coverage statistics of all samples, after capping.
```

## Examples
```
collect.coverage.stats.R samples.txt 20
```