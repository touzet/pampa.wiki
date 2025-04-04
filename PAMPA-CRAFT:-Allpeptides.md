The allpeptides module allows to infer all peptides from a set of FASTA sequences through in silico digestion. Masses are automatically computed using PTM inference (see [[PTMs]]). 
By default, length of the peptides ranges from 10 to 30 amino-acids, the enzyme is trypsin and in silico digestion allows up to one missed cleavages. These values can be modified in the config.json file, that is included in PAMPA distribution. 

As an option, allpeptide can be followed by a peak selection step when a collection of MS spectra for the same organism are available. In this case, the program will select peptides whose mass matches with peaks of the spectra.

## Usage

```
pampa_craft --allpeptides
   -f FASTA      Fasta file for new species
   -d DIRECTORY  Directory containing Fasta files for new species
   -l LIMIT      Limit file that allows to select a subset of Fasta sequences 
   -s SPECTRA    Path to the MS spectra used to filter out peptides according to the mass 
   -e ERROR      Error margin tolerance for finding matching peaks (should be used in conjunction with -s)
   -o OUTPUT     Path to the output file (new peptide table)
```

#### Target sequences (-f, -d and -l)

The target sequences consist of amino acid sequences in FASTA format that will undergo enzymatic digestion. These sequences can be provided either as a (multi-)FASTA file (using the -f option) or as multiple FASTA files within a directory (using the -d option). The use of either -f or -d is required. Additionally, users have the option to selectively limit the set of sequences to a specific subset of organisms, molecules, or sequence identifiers using the -l option.

_Option -f :_ The specified file can contain an arbitrary number of FASTA sequences, coming from various organisms. Refer to the [FASTA sequences](#FASTA sequences) section for details on the syntax used in FASTA headings.

_Option -d:_ The directory can contain an arbitrary number of FASTA files, following the same requirements as with '-f' option.
Only files with extension _.fa_ or _.fasta_ will be examined. 

_Option -l:_ This option allows to filter the set of FASTA sequences to limit the selection according to the organism (OS=), the taxid (OX=), the gene name (GN=), the sequence identifier (SeqID=). The full description of the syntax is given in section [Limiting searches](#Limiting-searches).

#### Mass spectra (-s) and error margin tolerance (-e)

Those two parameters come together and are optional. When all FASTA sequences are from a single species and mass spectra are available for that species, these parameters allow for the selection of only those peptides whose mass matches the observed peaks (up to -e).
See [[Mass spectra]] for more information about the format of the spectra and the usage of -e.

#### Output file (-o)

This is the name of the new peptide table containing candiates marker peptides created by the program. 


## Example

```
python3 pampa_craft.py --allpeptides -s SPECTRA_DIR -e 0.1 -f sequences.fasta -o output_table.tsv
```

This command generates all tryptic peptides from the sequences of sequences.fasta, computes the theoretical masses, and
select tryptic peptides that are present in at least half of the mass spectra present in SPECTRA_DIR. The chosen peptides are then compiled into a new table, output_table.tsv.

