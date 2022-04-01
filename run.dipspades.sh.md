## Description
Assemble in parallel using [dipSPAdes](https://cab.spbu.ru/files/release3.11.1/dipspades_manual.html) (Sofanova et al. 2015), SPAdes (Bankevich et al. 2012) and GNU parallel (Tange 2011).

## Usage
```
run.dipspades.sh -s <sample file> -r <directory> -t <integer>
```

## Dependencies
```
submit-commands-var.pl
```

## Arguments
```
# Required
-s      File with samples names, without header or '>'.
-r      Path to directory with extracted read pairs. Use the absolute path.

# Optional [DEFAULT]
-t [15] Number of samples processed in parallel.
``` 

## Details
The parallelization is over target regions found in the read pairs directory (`-r` option). Samples are assembled one after another.

## Value
DipSPAdes output for all samples and all regions.

## Examples
```
run.dipspades.sh -s samples.txt -r NovaSeq-run1_extracted -t 20
```

## Authors
Simon Crameri (ETHZ) and Stefan Zoller (GDC)


## References
- Bankevich, A., S. Nurk, D. Antipov, A. A. Gurevich, M. Dvorkin, A. S. Kulikov, V. M. Lesin, S. I. Nikolenko, S. Pham, A. D. Prjibelski, A. V. Pyshkin, A. V. Sirotkin, N. Vyahhi, G. Tesler, M. A. Alekseyev, and P. A. Pevzner. 2012. SPAdes: A New Genome Assembly Algorithm and Its Applications to Single-Cell Sequencing. *Journal of Computational Biology* 19:455-477.
- Safonova, Y., Bankevich, A., and Pevzner, P. A. 2015. dipSPAdes: Assembler for Highly Polymorphic Diploid Genomes. *Journal of Computational Biology* 22(6):528-45. [DOI](https://doi.org/10.1089/cmb.2014.0153).
- Tange, O. 2011. GNU parallel—The command-line power tool. *Login: The USENIX Magazine* 36:42-47.