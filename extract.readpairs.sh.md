### Description
For each region, extract read paires from ```.fastq.gz``` files based on whether at least one of the pairs mapped. Uses samtools (Li et al. 2009) and UNIX *mkfifo*.


### Usage
```
extract.readpairs.sh -q /path/to/readsfolder -m /path/to/mappedfolders -Q 10 -t 4
```


### Arguments
#### Required
```-q``` path to quality-filtered reads (.fastq.gz format)

```-m``` path to mapping directories (folder with subdirectory for each sample containing *Q${Q}*.bam files)


#### Optional
```-Q [10]``` extended read quality threshold. Will look for the corresponding *Q${Q}*.bam file in each subdirectory of ```-m```
```-t [15]``` number of threads.


### Details
- Best to run this script on a local scratch.


### Value
- ```samples.targets``` subdirectories with ```extracted_reads_SAMPLE.trimX.fastq.LOCUS.ids.fastq```, where X is 1 or 2.


### Authors
Simon Crameri (ETHZ) and Stefan Zoller (GDC)


### References
- Li, H., B. Handsaker, A. Wysoker, T. Fennell, J. Ruan, N. Homer, G. Marth, G. Abecasis, R. Durbin, and G. P. D. P. Subgroup. 2009. The Sequence Alignment/Map format and SAMtools. 