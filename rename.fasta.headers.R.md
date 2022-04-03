## Description
Batch rename sequence identifiers from a FASTA file using regular expressions or a string split.

## Usage
```
rename.fasta.headers.R <file> <string> <BOOLEAN> <BOOLEAN>
```

## Dependencies
```

```


## Arguments
```
# Required
1) <file|CHR>:               Path to .fasta file.
2) <pattern1|CHR|BOOLEAN>:   1st regex pattern to globally replace with ''. 
                             All matching substrings, not only the first, will be replaced.
                             If FALSE ('FALSE', 'F', 'false', 'f', 'False'), no pattern replacement is done.
                        
3) <pattern2|CHR|BOOLEAN>:   2nd regex pattern to globally replace with ''.
                             All matching substrings, not only the first, will be replaced.
                             If FALSE ('FALSE', 'F', 'false', 'f', 'False'), no pattern replacement is done.
4) <splitchar|CHR|BOOLEAN>:  Split character. Only the string to the left of the split will be retained.
                             Can be multi-character.
                             If FALSE ('FALSE', 'F', 'false', 'f', 'False'), no string splitting is done.

# Optional
--
```


## Details
This DIRECTLY and potentially IRREVERSIBLY changes the sequnence names in your FASTA file. If in doubt, it is recommended to test the renaming procedure on a copy of your FASTA file first to make sure that everything works as intended.

## Value
In-place relabelled FASTA sequence names.

## Examples
```
# Remove the suffix '.all.aln.etr.itr' from fasta sequence names
rename.fasta.headers.R consensus.fasta '.all.aln.etr.itr' FALSE FALSE

# Remove any text after '__' from fasta sequence names
rename.fasta.headers.R consensus.fasta FALSE FALSE '__'

# Remove any instance of '_LG_' or '_Scaffold_' and all text after '__' from fasta sequence names
rename.fasta.headers.R consensus.fasta '_LG_' '_Scaffold_' '__'
```