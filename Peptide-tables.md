In PAMPA, peptide markers are organized within _peptide tables_, which can serve to collect, store, and exchange data. peptide markers.  
Peptide markers are described by either their sequence or mass, or both, and coupled with taxonomic information. It can also contain additional metadata that eases readability and traceability: taxonomic rank (species, genus, family,...), taxonomic identifiers, description of post-translational modifications applied to the peptide, marker name, peptide mass, gene name (e.g., COL1A1), position of the peptide within the helical region (following the nomenclature of Brown et al. 2021), sequence identifier(s) of the protein sequence from which the peptide is derived when necessary, start and end positions of the peptide within the protein sequence, status of the peptide (genetics, MS, MS/MS) and any additional comments about the marker. 



## Definition and construction 

A peptide table is a TSV file where the first row of the file contain column headings, each other row corresponds to a peptide and each column to a field. 

Fourteen fields are recognized by PAMPA.

* Rank: Taxonomic rank
* Taxid: Taxonomic identifier
* Taxon name: Scientific name
* Sequence: Marker peptide sequence
* PTM: Description of post-translational modifications (PTMs) applied to the marker peptide (see [[PTMs]]). 
* Marker: Marker name
* Mass: Peptide mass
* Gene: Gene name, e.g., COL1A1
* Hel: Start position of the peptide marker relatively to the helical region
* Length: Length of the peptide marker
* SeqId: Sequence identifier(s) of the protein sequence from which the marker peptide is derived
* Begin: Start position of the peptide marker within the protein sequence
* End: End position of the peptide marker within the protein sequence
* Status: 
* Comment: Additional comments about the marker

Most of these fields are optional and are here for reference and traceability. Only the following information is mandatory:

* You must provide either a TaxID or a taxon name for the peptide marker. 

*  You should furnish either a sequence, possibly with a PTM description, or a mass for your marker peptide. If the sequence is provided without a mass, the program will automatically compute the mass from it. To do so, it will utilize either the PTM description (when available) or infer potential PTMs from the sequence.

Lastly, you have the option to include additional fields (i.e., extra columns) for your own purposes. These fields will be disregarded by PAMPA.

## Where to find peptide tables, how to generate them ? 

There are several ways to obtain peptide tables.

*  Several pre-defined tables are included with the PAMPA code, accessible in the Peptide_tables directory. Please avoid relocating or altering these files, as they are utilized by PAMPA LIGHT. 

* You can manually create peptide table files using any spreadsheet software and opting for the TSV export format. 

* [[PAMPA CRAFT]] offers automated or semi-automated methods for generating or supplementing peptide tables.