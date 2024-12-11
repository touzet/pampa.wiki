
[TOC]

As the name suggests, PAMPA LIGHT is a streamlined version of PAMPA, focusing on essential features for species identification. It takes a set of mass spectra as input and attempts to determine the best taxonomic assignment for each of them through the utilization of a curated compilation of marker peptides. 

## Command-line

```
usage: python3 pampa_light.py 
	[-h]
	(-s SPECTRA PATH)
	(-e ERROR MARGIN)
	(-o OUTPUT FILE)
	(--mammals)
	[-l LIMIT]
```

As an example, the command below executes the program on all mass spectra within the 'SpectraFolder' directory, compiles the primary results into the TSV file 'resultFile.tsv'. The taxonomic model utilized is 'mammals', and the error margin for masses is set to 0.1.

```
python3 pampa_light.py -s SpectraFolder -e 0.1 -o resultFile.tsv --mammals
```




## Options

#### Mass spectra (-s) 

[Required] The program processes a batch of mass spectra simultaneously. All mass spectra files are contained within the same folder, with one file dedicated to each mass spectrum. These files should have one of the following extensions: .csv or .txt (in CSV format), .mgf (in MGF format), or .mzML (in mzML format). Any other files present will be disregarded. You can specify the path to the folder using the '-s' option.

 - _CSV format_: It consists of two columns. The first column is designated for mass (m/z), and the second column records intensity (I). Columns are separated by either a comma (',') or a semicolon (';'). The initial row serves as the header.
 - _MGF format_: Mascot Generic Format
 - _mzML format_: see https://www.psidev.info/mzML
    
In all cases, we recommend deisotoping and calibrating the mass spectra before processing them.

#### Error margin tolerance (-e)

[Required] The error margin is related to the resolution of the mass spectrometer, that is its ability to distinguish closely spaced peaks. We employ it to set an upper bound on the deviation between a peak and the theoretical mass of the marker peptide. This option can be expressed in Daltons or in ppm.
 -  If the value is smaller than 1, it is assumed to be in Da (Daltons). In this case, recommended values are  0.1 for maldi TOF, and 0.01 for maldi FT.
 -  If the value is larger than 1, it is assumed to be in ppm (parts per million). In this case, recommended values are 50 for maldi TOF, and 5 for maldi FTICR.

#### <a id="peptide"></a>Organism selection (-- mammals)


[Required] PAMPA LIGHT utilizes a predefined set of peptide markers in conjunction with the NCBI taxonomy for species identification. The markers are accessible through _peptide tables_, which are stored in TSV files distributed with the code (see the [Peptide tables](Peptide tables)  page), together with the taxonomy (see the [Taxonomy](#Taxonomy) section). Please avoid relocating or altering these files, as it may damage the behaviour of PAMPA.

If you want to use custom peptide tables, with your own set of peptide markers, you may use PAMPA CLASSIFY, instead of PAMPA LIGHT. 
PAMPA CLASSIFY is an advanced version of PAMPA LICHT, which allows for more flexibility.

#### <a id="limit"></a> Limiting search (-l)

[Optional] It is possible to filter the marker peptides to consider to limit the search according to various criteria such as organism (OS=), taxid (OX=), gene name (GN=), sequence identifier (SeqID=), or PTMs (PTM=). For that, you can use the '-l' option together with a _limit file_ . The full description of the syntax is given in section [[Limiting search][ ]]. 



#### Output files (-o)

[Required]  This option enables you to specify the name of the main output file, in TSV format. You can include the desired path to the directory where the file should be created. If the specified directory does not exist, it will be created automatically.

## Output files

For each spectrum, the output file will give the best assignment, based on the best P-value.  It contains the following information:
- Peaks from the spectrum that match the marker peptides,
- Pvalue: Pvalue of the assignment  
- Score: the total number of marker peptides, 
- Assignment: largest subtree of the taxonomy that is compatible with the marker peptides found,
- Rank: Taxonomic rank of the assignment (e.g. species, genus, family),
- Species: the list of species supporting the assignment.

Two other accompanying files are automatically created, in the same directory.

- detail_&lt;outputfile&gt; (TSV file): this file contains the detail of the assignment: which markers are found for which species. It also provides the intensity of the peaks used in the assignment.
- report_&lt;outputfile&gt; (TXT file): this file contains a report on the run's inputs (number of mass spectra, number of species tested,  parameters...)
