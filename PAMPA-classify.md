
PAMPA CLASSIFY represents an advanced version of PAMPA light, offering users the capability to utilize their personalized set of marker peptides and taxonomies for species assignment. Additionally, in situations where no marker peptides are available, it is possible to supply FASTA sequences for the automatic inference of peptides through in silico digestion.

## Quick start

## Command-line

```
usage: 
 
 python3 pampa_classify.py 
	[-h]
	(-s SPECTRA PATH)
	(-e ERROR MARGIN)
	(-o OUTPUT FILE)
	(-p PEPTIDE TABLE... | -f FASTA file | -d FASTA dir)
	[-l LIMIT]
	[-t TAXONOMY]
	[-n NEIGHBOURING]
	[-a]
        [--deamidation]

options:
  -h, --help        show this help message and exit

general options:
  -s SPECTRA        Path to the spectra files. Authorized formats are  cvs, mgd and mzML. csv and mgd files should contain one 
                    spectrum per file. mzML files can contain several spectra
  -e ERROR          Maximal error margin tolerance for the observation (in Dalton or ppm). 
  -o OUTPUT         Output path (should include the output file name)

options for organism and peptide marker selection:
  -p PEPTIDE_TABLE  Peptide table (TSV file)
  -f FASTA          Fasta sequences, for in silico digestion
  -d DIRECTORY      Directory where to find Fasta files
  -l LIMIT          XXXXLimit the set of peptides or fasta sequences to organisms, molecules or sequence ID specified
                    in this file (TSV file), optional.
  -t TAXONOMY       Taxonomy (TSV file), optional.
  --deamidation.    XXXX

options for suboptimal solutions:
  -n NEIGHBOUR      Provide near-optimal solutions within a specified percentage margin, ranging between 0 and 100.
                    Default is 100. With -n 100, only optimal solutions are provided.
  -a                Provide all solutions, and not only suboptimal solutions, within the percentage margin specified
                    with option -n. 

```


## General options

####   -s SPECTRA           

 Path to the spectra files (one spectrum per file). Authorized formats: cvs, mgd, mzML.
####  -e ERROR              

Error margin tolerance for the observation (in Dalton or ppm). Recommended values: 0.02 for maldi FT and 0.1 for maldi TOF.
####  -o OUTPUT 
            Output path (should include the output file name)
####  --deamidation         

Apply deamidation to peptide markers. Can be used in conjunction with the -l option to specify the list of peptide markers
                        to process. By default, all markers are processed.

## Selection of organisms, basic usage

  --mammals             use pre-computed peptide table and taxonomy for mammals.

## Selection of organisms, advanced usage

#### Peptide table (-p)

This option allows you to employ your own set of peptide markers. This set should be structured within a _peptide table_, formatted as a TSV (Tab-Separated Values) file. The specific format details for peptide tables are described in the [[Peptide tables|Peptide tables]] section.  

Note that you can specify multiple peptide tables by using the -p option repeatedly.  


#### Running the program without peptide tables (-f and -d)

When no peptide markers are available, it is possible to provide FASTA sequences for the representative species instead. These sequences will undergo in silico digestion to identify all tryptic peptides, allowing for up to one missed cleavage. Masses are then automatically computed. 

The provided sequences can be available either in a (multi-)FASTA file ('-f'option), or in a directory containing FASTA files ('-d' option). In both cases, the set of sequences can optionnally be _limited_ to a subset of organisms, molecules or sequence identifiers with '-l' option.

_Option -f :_ The specified file can contain an arbitrary number of FASTA sequences, coming from various organisms. Refer to the [FASTA sequences](#FASTA sequences) section for details on the syntax used in FASTA headings.

_Option -d:_ The directory can contain an arbitrary number of FASTA files, following the same requirements as with '-f' option.
Only files with extension _.fa_ or _.fasta_ will be examined. 

#### Taxonomy (-t)

[Optional]  The program provides an optional feature to include taxonomic information in species identification. In this scenario, you can either provide a taxonomy file or utilize a pre-defined taxonomy file available in the Taxonomy directory. Instructions for constructing your own taxonomy file are detailed in the  [Taxonomy](#Taxonomy) section.

When this option is invoked, the software will indicate, for each spectrum, the taxonomic resolution of the assignment. This is computed as the largest clade of the taxonomy that is compatible with the prediction.

 

## Options to limit peptide markers
  -l LIMIT              Limit the set of peptides or fasta sequences to organisms, molecules or sequence ID specified in this file (TXT file)

## Options for suboptimal solutions

[Optional]  By default, PAMPA identifies the species with the lower P-value. 
The -n option allows to obtain also near-optimal solutions. For that, you can set the suboptimality 
range as a percentage from 0 to 100, with the default being 100 
(corresponding to solutions with the highest number of marker peptides). 
For example, if the optimal solution has 11 marker peptides, '-n 80' will provide solutions with 9 markers or more.

The '-a' option is linked to the '-n' option and modifies its behavior. When the '-n' option is used alone, it generates only near-optimal solutions that are not included in any other solution. However, when used together with '-n,' the '-a' option makes the program compute all solutions, even those that are included in other solutions.  




