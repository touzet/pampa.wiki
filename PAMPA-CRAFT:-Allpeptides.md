The allpeptides module allows to infer all tryptic peptides from a set of FASTA sequences through in silico digestion. Masses are automatically computed using PTM inference (see [[PTMs]]). 
By default, length of the peptides ranges from 10 to 30 amino-acids, and in silico digestion allows up to one missed cleavages. These values can be modified in the config.json file, that is included in PAMPA distribution. As an option, allpeptide can be followed by a peak selection step when a collection of MS spectra for the same organism are available.

## Usage

```
pampa_craft --allpeptides
   -f FASTA      Fasta file for new species
   -d DIRECTORY  Directory containing Fasta files for new species
   -l LIMIT      Limit file that allows to select a subset of Fasta sequences (tokens OS, OX, and GN)
   -s SPECTRA    Path to the MS spectra used to filter out tryptic markers according to the presence or absence of their mass 
   -e ERROR      Error margin tolerance for finding matching peaks (should be used in conjunction with -s)
   -o OUTPUT     Path to the output file (new peptide table)
```

#### Target sequences (-f, -d and -l)

The target sequences consist of amino acid sequences in FASTA format that will undergo tryptic digestion. These sequences can be provided either as a (multi-)FASTA file (using the -f option) or as multiple FASTA files within a directory (using the -d option). The use of either -f or -d is required. Additionally, users have the option to selectively limit the set of sequences to a specific subset of organisms, molecules, or sequence identifiers using the -l option.

_Option -f :_ The specified file can contain an arbitrary number of FASTA sequences, coming from various organisms. Refer to the [FASTA sequences](#FASTA sequences) section for details on the syntax used in FASTA headings.

_Option -d:_ The directory can contain an arbitrary number of FASTA files, following the same requirements as with '-f' option.
Only files with extension _.fa_ or _.fasta_ will be examined. 

_Option -l:_ This option allows to filter the set of FASTA sequences to limit the selection according to the organism (OS=), the taxid (OX=), the gene name (GN=), the sequence identifier (SeqID=). The full description of the syntax is given in section [Limiting searches](#Limiting-searches).

#### Mass spectra (-s) 

The program processes a batch of mass spectra simultaneously. All mass spectra files are contained within the same folder, with one of the following extensions: .csv or .txt (in CSV format), .mgf (in MGF format), or .mzML (in mzML format). Any other files present will be disregarded. See [[Mass spectra]] for more information about the format and the requirements.

 
#### Error margin tolerance (-e)

The error margin is related to the resolution of the mass spectrometer, that is its ability to distinguish closely spaced peaks. We employ it to set an upper bound on the deviation between a peak and the theoretical mass of the marker peptide. This option can be expressed in Daltons or in ppm.
 -  If the value is smaller than 1, it is assumed to be in Da (Daltons). In this case, recommended values are  0.1 for maldi TOF, and 0.01 for maldi FT.
 -  If the value is larger than 1, it is assumed to be in ppm (parts per million). In this case, recommended values are 50 for maldi TOF, and 5 for maldi FTICR.


#### Output file (-o)

This is the name of the new table containing tryptic peptides created by the program. 


## Example

```
python3 pampa_craft.py --allpeptides -s SPECTRA_DIR -e 0.1 -f sequences.fasta -o outpute_table.tsv
```

This command generates all tryptic peptides from the sequences of sequences.fasta, computes the theoretical masses, and
select tryptic peptides that are present in at least half of the mass spectra present in SPECTRA_DIR. The chosen peptides are then compiled into a new table, output_table.tsv.

