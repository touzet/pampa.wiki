The module PAMPA CRAFT  is for the design of custom peptide tables, that can then be utilized by [[PAMPA CLASSIFY]].

It offers five distinct approaches for constructing a new peptide table or enriching an existing peptide table. 

### allpeptides

This module takes as input a set of amino-acids sequences (typically COL1A1 and COL1A2), generates all tryptic peptides together with their theoretical mass and constructs a peptide table from these peptides.

### deamidation

This module takes as input a peptide table, and adds deamidation modifications.

### fillin

This module allows to supplement an existing peptide table by filling in missing values. This option allows to compute theoretical masses of peptides, add PTMs, find the position of a peptide within a protein sequence, compute the positions within the helical region, find plausible peptides from their mass, verify wether a peptide is enzymatically digested. 

### homology

This module takes as input a set of amino acid sequences (typically COL1A1 and COL1A2) along with a peptide table containing known markers from related species. It generates new peptide markers based on sequence similarity. It also verifies whether the newly generated markers are enzymatically digested.

[More information](PAMPA CRAFT: homology)

### selection

This module takes as input a peptide table and a collection of MS spectra from the same species. It selects peptide markers from the table that correspond to peaks in the spectra.

The selection module can be used alone or combined with any of the four other modules.
For example, _selection_ used in conjunction with _allpeptides_ will cause the program to generate all tryptic peptides, computes their masses, and then selecting only peptides whose theoretical mass matches peaks from the set of spectra. Similarly, _selection_ used in conjunction with _deamidation_ will systematically  apply one deamidation to any legit peptide and then select those whose mass is visible in the set of spectra.

### Usage

```
pampa_craft  [-h] 
   [--homology | --allpeptides | --fillin | --deamidation] 
   [-f FASTA | -d DIRECTORY] [-p PEPTIDE_TABLE] [-s SPECTRA PATH] [-t TAXONOMY] [-l LIMIT] -o OUTPUT 
```

The description of each of these options is provided below.


## Allpeptides

This option allows to infer all tryptic peptides from a set of FASTA sequences through in silico digestion, allowing for up to one missed cleavage. Masses are then automatically computed using PTM inference (see [[PTMs]]).

By default, length of the peptides ranges from 10 to 30 amino-acids. These values can be modified in the config.json file, that is included in PAMPA distribution.

```
usage:
pampa_craft --allpeptides
   -f FASTA      Fasta file for new species
   -d DIRECTORY  Directory containing Fasta files for new species
   -l LIMIT      Limit file that allows to select a subset of Fasta sequences (tokens OS, OX, and GN)
   -s SPECTRA    Path to the MS spectra used to filter out tryptic markers according to the presence or absence of matheir mass 
   -e ERROR      Error margin tolerance for finding matching peaks (should be used in conjunction with -s)
   -o OUTPUT     Path to the output file (new peptide table)
```

#### Target sequences (-f, -d and -l)

The target sequences consist of amino acid sequences in FASTA format that will undergo tryptic digestion. These sequences can be provided either as a (multi-)FASTA file (using the -f option) or as multiple FASTA files within a directory (using the -d option). The use of either -f or -d is required. Additionally, users have the option to selectively limit the set of sequences to a specific subset of organisms, molecules, or sequence identifiers using the -l option.

_Option -f :_ The specified file can contain an arbitrary number of FASTA sequences, coming from various organisms. Refer to the [FASTA sequences](#FASTA sequences) section for details on the syntax used in FASTA headings.

_Option -d:_ The directory can contain an arbitrary number of FASTA files, following the same requirements as with '-f' option.
Only files with extension _.fa_ or _.fasta_ will be examined. 

_Option -l:_ This option allows to filter the set of FASTA sequences to limit the selection according to the organism (OS=), the taxid (OX=), the gene name (GN=), the sequence identifier (SeqID=). The full description of the syntax is given in section [Limiting searches](#Limiting-searches).



#### Output file (-o)

This is the name of the new table containing tryptic peptides created by the program. 


#### Examples

```
python3 pampa_craft.py --allpeptides -s SPECTRA_DIR -e 0.1 -f sequences.fasta -o outpute_table.tsv
```

This command generates all tryptic peptides from the sequences of sequences.fasta, computes the theoretical masses, and
select tryptic peptides that are present in at least half of the mass spectra present in SPECTRA_DIR. The chosen peptides are then compiled into a new table, output_table.tsv.

## --fillin option

This option allows to fill in missing fields in a peptide table. It is of particular interest, for instance, in supplementing a manually created peptide table from partial data available in the literature or to identify markers characterized by their location in the amino-acids sequence.

It can automatically compute masses for peptides that lack  this information.  Peptide mass is computed from the peptide sequence and the PTM description. If no PTM description is provided, PTMs are determined automatically based on the rules outlined in the [[PTMs]] page. 

If FASTA sequences are provided, it can calculate peptide positions or, conversely, deduce the sequence of a peptide marker from its position in the sequence. If only the mass is available, it will search for all tryptic peptides whose mass is compatible.

Lastly, it can also check wether a given 

```
 python3 pampa_craft --fillin 
   -p PEPTIDE_TABLE Peptide table to supplement

   -o OUTPUT        Path to the output file (new peptide table)
   -e ERROR.        Error margin tolerance (needed for
```

#### Peptide table (-p)

Name of the peptide table to complete. 

#### Output file (-o)

Name of the new table obtained by completion of the input table.  

#### Error margin tolerance (-e)

This option is used when sequence 

### Spectra filtering: -s and -e options

This pair of option enables filtering markers based on peaks identified within a set of mass spectra. It can be applied in conjunction with --homology, --allpeptides, --fillin or independently. 



```
python3 pampa_craft.py --fillin -p table_A -s SPECTRA_DIR   -e 0.1 -o new_table.tsv
```

This command fills in missing information in table_A (like missing masses) and selects peptides whose masses are present in at least half of the mass spectra in SPECTRA_DIR. The chosen peptides are then compiled into a new table, new_table.tsv.


```
python3 pampa_craft.py -p table_A -s SPECTRA_DIR  -e 0.1 -o new_table.tsv
```

In contrast to the previous example, this command uses peptide markers from table_A as they are. So those with missing masses are ignored. The command selects peptides whose masses are present in at least half of the mass spectra in SPECTRA_DIR. The chosen peptides are then compiled into a new table, new_table.tsv.
