This option allows to fill in missing fields in a peptide table. It is of particular interest, for instance, in supplementing a manually created peptide table from partial data available in the literature or to identify markers characterized by their location in the amino-acids sequence.

It can automatically compute masses for peptides that lack  this information.  Peptide mass is computed from the peptide sequence and the PTM description. If no PTM description is provided, PTMs are determined automatically based on the rules outlined in the [[PTMs]] page. 

If FASTA sequences are provided, it can calculate peptide positions or, conversely, deduce the sequence of a peptide marker from its position in the sequence. If only the mass is available, it will search for all tryptic peptides whose mass is compatible.

Lastly, it can also check wether a given 

### Usage

```
 python3 pampa_craft --fillin 
   -p PEPTIDE_TABLE Peptide table to supplement
   
   -o OUTPUT        Path to the output file (new peptide table)
   -e ERROR.        Error margin tolerance (needed for
```

#### Peptide table (-p)

Name of the peptide table to complete. PAMPA CRAFT will attempt to fill in all blank cells and blank columns.

#### Output file (-o)

Name of the new table obtained by completion of the input table.  

#### Error margin tolerance (-e)

This option is used when peptide sequences are guessed from their observed mass. 

### Examples

#### Example 1: finding peptide markers by their positions

| Family | TaxID | Species | Marker | Sequence | Mass | PTM | Hel | Length | Gene | SeqID |
|--------|-------|---------|--------|----------|------|-----|-----|--------|------|-------|
|        |.      |.        | P2.    |.         |      |.    | 433 | 18.    |COL1A2|.      |
