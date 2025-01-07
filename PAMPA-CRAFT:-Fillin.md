This option allows to fill in missing fields in a peptide table. It is of particular interest, for instance, in supplementing a manually created peptide table from partial data available in the literature or to identify markers characterized by their location in the amino-acids sequence.

It can automatically compute masses for peptides that lack  this information.  Peptide mass is computed from the peptide sequence and the PTM description. If no PTM description is provided, PTMs are determined automatically based on the rules outlined in the [[PTMs]] page. 

If FASTA sequences are provided, it can calculate peptide positions or, conversely, deduce the sequence of a peptide marker from its position in the sequence. If only the mass is available, it will search for all tryptic peptides whose mass is compatible.

Lastly, it can also check wether a given 

### Usage

```
 python3 pampa_craft --fillin 
   -p PEPTIDE_TABLE Peptide table for which missing information should be completed
   -f FASTA         Fasta file for supplementary sequences
   -d DIRECTORY     Directory containing Fasta files for supplementary sequences
   -l LIMIT         Limit file to specify constraints on the set of sequences
   -t TAXONOMY      Taxonomy (TSV file)    
   -o OUTPUT        Path to the output file (new peptide table)
   -e ERROR         Error margin tolerance (needed for
```

#### Peptide table (-p)

Name of the peptide table to complete. PAMPA CRAFT will attempt to fill in all blank cells and blank columns.

#### Output file (-o)

Name of the new table obtained by completion of the input table.  



#### Error margin tolerance (-e)

This option is used when peptide sequences are guessed from their observed mass. 

### Example 1 : Identifying peptide markers based on their positions within the helical region.
 
1. Create a FASTA file containing the COL1A2 sequences for _Mus musculus_,  _Rattus norvegicus_ and _Rattus rattus_: murine.fasta


2. Create a peptide table with the following headers, and one raw to describe the P2 marker: P2_peptide_table.tsv

| Taxon | Marker | Sequence | Mass | PTM | Hel | Length | Gene | Digested|
|-------|--------|----------|------|-----|-----|--------|------|---------|
|       |   P2   |          |      |     | 292 |   18   |COL1A2|

3. Type the command.

```
python3 pampa_craft.py --fillin -p peptide_table_P2.tsv -f murine.fasta -o output_P2.tsv 
```

| Taxon | Marker | Sequence | Mass | PTM | Hel | Length	| Gene | Digested |
|-------|--------|----------|------|-----|-----|--------|------|----------|
|Rattus rattus|	P2	|GSPGEPGSAGPAGPPGLR|	1608.7612401848|	3H|	292|	18|	COL1A2| Yes |
|Rattus norvegicus|	P2|	GSPGEPGSAGPAGPPGLR|	1608.7612401848|	3H	|292|	18|	COL1A2| Yes |
|Mus musculus|	P2	| GSPGEAGSAGPAGPPGLR|	1566.75067512066|	2H|	292|	18|	COL1A2| Yes |

See the result file output_P2.tsv


