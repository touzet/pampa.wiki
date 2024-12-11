# Peptide tables

Peptide markers are organized within peptide tables, which are TSV files where each column corresponds to a field. Fourteen fields are recognized by the program.

* Rank: Taxonomic rank
* Taxid: Taxonomic identifier
* Taxon name: Scientific name
* Sequence: Marker peptide sequence
* PTM: Description of post-translational modifications (PTMs) applied to the marker peptide (see [PTM description](https://github.com/touzet/pampa/blob/main/README.md#PTM-description) section).
* Marker: Marker name
* Mass: Peptide mass
* Gene: Gene name, e.g., COL1A1
* Hel: Start position of the peptide marker relatively to the helical region
* Length: Length of the peptide marker
* SeqId: Sequence identifier(s) of the protein sequence from which the marker peptide is derived
* Begin: Start position of the peptide marker within the protein sequence
* End: End position of the peptide marker within the protein sequence
* Comment: Additional comments about the marker

The first row of the file should contain column headings.
Most of these fields are optional and are here for reference and traceability. Only the following information is mandatory:

* You must provide either a TaxID or a taxon name for the peptide marker. 

*  You should furnish either a sequence, possibly with a PTM description, or a mass for your marker peptide. If the sequence is provided without a mass, the program will automatically compute the mass from it. To do so, it will utilize either the PTM description (when available) or infer potential PTMs from the sequence.

Lastly, you have the option to include additional fields (i.e., extra columns) for your own purposes. These fields will be disregarded by PAMPA.

## Where to find peptide tables, how to generate them ? 

There are several ways to obtain peptide tables.

*  Several pre-defined tables are included with the PAMPA code, accessible in the Peptide_tables directory. Please avoid relocating or altering these files, as they are utilized by PAMPA LIGHT. 

* You can manually create peptide table files using any spreadsheet software and opting for the TSV export format. 

* [PAMPA CRAFT](https://github.com/touzet/pampa/blob/main/README.md#PAMPA-CRAFT) offers automated or semi-automated methods for generating peptide tables.