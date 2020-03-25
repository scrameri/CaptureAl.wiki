### Description
Perform coverage analysis after running bwa mem. Uses GNU parallel (Tange 2011).


### Usage
```
get.coverage.stats.sh -s samples.txt -Q 10 -t 8
```


### Arguments
#### Required
```-s``` file with sample basenames.

```-Q``` integer bwa mem extended quality threshold.


#### Optional
```-t [8]``` integer number of threads.



### Details
Performs several consecutive steps, for multiple samples in parallel. It first collects basic mapping statistics from *flagstat files, then calculates covered lengths and average coverage for each reference sequence, creates a summary table with the number of regions exceeding 1, 10, 20, etc. fold average coverage in the aligned portion, and collects these coverage statistics.


### Value
- *sorted.bam.coverage.txt for each sample
- *coverage.above.threshold.txt for each sample
- mapping.stats.txt collected from all samples
- coverage.stats.txt collected from all samples


### Authors
Simon Crameri (ETHZ) and Stefan Zoller (GDC)


### References
- Tange, O. 2011. GNU parallel—The command-line power tool. Login: The USENIX Magazine 36:42-47.