### Usage
```
run.bwamem.sh -s samples.txt -r reference.fasta -e .trim1.fatstq.gz,.trim2.fastq.gz -T 10 -Q 10 -d /path/to/reads -t 4
```

### Details
- sample file (-s option) must contain the basenames of all samples to be mapped (basenames = filenames without file e
xtensions, might be 'SH598_S16_L001')
- sample file extensions (-e option) of files 'SH598_S16_L001.trim1.fastq.gz' and 'SH598_S16_L001.trim2.fastq.gz' migh
t be '.trim1.fastq.gz,.trim2.fastq.gz'
-> just one name per sample for paired data (where the two files have the same basename, but different file extensio
ns, see -e option)

### Required arguments
```-r``` reference fasta file

```-e``` sample file(s) extension(s). E.g. '.fasta' or '.trim.fq.gz' [unpaired] or '.trim1.fastq,.trim2.fastq' [paired]. This will determine whether bwa-mem is run using paired or unpaired data. Use a ',' to separate extensions of read pairs.

### Optional arguments
```-T [10]``` bwa mem -T mapping quality parameter [quality of .mapped.sorted.bam output]

```-Q [20]``` high-quality portion mapping parameter, must be >= -T. Defines the portion of reads considered to have mapped with high quality [quality of .mapped.Q${Q}.sorted.bam]

```-d [pwd]``` /path/to/samples

```-t [3]``` number of samples processed in parallel. Can be between 1 (uses 5 CPU cores in total) and 4 (uses 20 CPU core
s in total)

### Value
- one output folder for each line in  ```samples.txt```
- each folder will contain .bam, .mapped.sorted.bam(.bai), .mapped.Q${Q}.sorted.bam(.bai), .mapped.sorted.Q$
{Q}.bam.html, .flagstats and .log files 

### Authors
Simon Crameri (ETHZ) and Stefan Zoller (GDC)