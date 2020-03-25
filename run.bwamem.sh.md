### Description
Map *single-end* or *paired-end* reads of multiple samples in parallel using GNU parallel (Tange 2011), *bwa mem* (Li 2013) and *samtools* (Li *et al.* 2009).


### Usage
```
run.bwamem.sh -s samples.txt -r reference.fasta -e .trim1.fatstq.gz,.trim2.fastq.gz -T 10 -Q 10 -d /path/to/reads -t 4
```


### Arguments
#### Required
```-s``` sample file with sample basename(s) (see Details)

```-r``` FASTA file with reference sequences to map to.

```-e``` sample file(s) extension(s). E.g. '.fasta' or '.trim.fq.gz' for a mapping using **single-end** reads or '.trim1.fastq,.trim2.fastq' for a mapping using **paired-end** reads. Use a ',' to separate extensions of read pairs.


#### Optional
```-T [10]``` bwa mem -T mapping quality parameter. Used to generate *.mapped.sorted.bam output.

```-Q [20]``` high-quality portion mapping parameter, must be >= -T. Defines the portion of reads considered to have mapped with high quality after mapping is completed. Used to generate *.mapped.Q${Q}.sorted.bam output.

```-d [pwd]``` /path/to/samples

```-t [3]``` number of samples processed in parallel. Each job uses 5 CPU cores (```-t 5``` passed to each ```bwa mem``` job). Setting ```-t 4``` uses 20 CPU cores in total.


### Details
- the sample file (```-s``` option) contains the basenames of all samples to be mapped in parallel (one sample basename per row, no header). A basename of ```sample1.trim1.fastq.gz``` and ```sample1.trim2.fastq.gz``` would simply be ```sample1``` if the respective ```-e``` argument is set to ```.trim1.fastq.gz,.trim2.fastq.gz```


### Value
- one output folder for each line in  ```samples.txt```
- each folder will contain .bam, .mapped.sorted.bam(.bai), .mapped.Q${Q}.sorted.bam(.bai), .mapped.sorted.Q$
{Q}.bam.html, .flagstats and .log files 


### Authors
Simon Crameri (ETHZ) and Stefan Zoller (GDC)


### References
- Li, H. 2013. Aligning sequence reads, clone sequences and assembly contigs with BWA-MEM. arXiv:1303.3997v1302.
- Li, H., B. Handsaker, A. Wysoker, T. Fennell, J. Ruan, N. Homer, G. Marth, G. Abecasis, R. Durbin, and G. P. D. P. Subgroup. 2009. The Sequence Alignment/Map format and SAMtools. Bioinformatics 25:2078-2079.
- Tange, O. 2011. GNU parallel—The command-line power tool. Login: The USENIX Magazine 36:42-47.