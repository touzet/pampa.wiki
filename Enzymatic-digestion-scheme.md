## General principle

Several modules of PAMPA apply in silico digestion to generate peptides from protein sequences:
* Classify, when using FASTA sequences insetad of a peptide table to achieve species identification
* Homology, to check wether the peptides found by sequence alignment are correctly cleaved
* Allpeptides, to generate all possible peptides and use them in a peptide table
* Fillin, to add the digestion status in the peptide table.

By default, PAMPA generates all tryptic peptides from 12 to 33 amino acids, and enables up to one missed cleavage site. 

## Modification of the digestion scheme


**Web interface**: all values can be changed in the <i>Parameters for in silico digestion</i> panel.


**Command-line**: you can copy the config.json file and create your own config file  
with the desired values. 

```
"enzyme": "trypsin",
"number_of_missed_cleavages": 1,
"min_peptide_length":12,
"max_peptide_length":33,
```

The list of available enzymes is
* "arg-c"
* "asp-n"
* "chymotrypsin high specificity"
* "chymotrypsin low specificity"
* "glutamyl endopeptidase"
* "pepsin ph1.3"
* "pepsin ph2.0"
* "proline endopeptidase"
* "trypsin"
* "trypsin_exception"

Be careful to respect the wording and all special characters (blank, '-', '_')

The option to use your edited config file when launching PAMPA is "-c".


