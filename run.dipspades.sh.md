### Description
Assemble in parallel using SPAdes (Bankevich et al. 2012) and GNU parallel (Tange 2011).


### Usage
```
run.dipspades.sh -s samples.txt -r /path/to/readpairs -t 4
```


### Arguments
#### Required
```-s``` samples file.

```-r``` path to directory with extracted read pairs.


#### Optional
```-t [15]``` number of threads.


### Details
Executes parallel read assembly for multiple samples. Each job executes a per-region assembly of extracted reads in a loop.


### Value
SPAdes output for all samples and all regions.


### Authors
Simon Crameri (ETHZ) and Stefan Zoller (GDC)


### References
- Bankevich, A., S. Nurk, D. Antipov, A. A. Gurevich, M. Dvorkin, A. S. Kulikov, V. M. Lesin, S. I. Nikolenko, S. Pham, A. D. Prjibelski, A. V. Pyshkin, A. V. Sirotkin, N. Vyahhi, G. Tesler, M. A. Alekseyev, and P. A. Pevzner. 2012. SPAdes: A New Genome Assembly Algorithm and Its Applications to Single-Cell Sequencing. Journal of Computational Biology 19:455-477.
- Tange, O. 2011. GNU parallel—The command-line power tool. Login: The USENIX Magazine 36:42-47.