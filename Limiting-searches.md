
Both PAMPA CLASSIFY and PAMPA CRAFT make it possible to filter the peptide table or the peptide sequences to limit the search according to various criteria such as organism, gene name, sequence identifier, PTMs, etc.  This is done by creating a _limit file_ that contains a list of constraints. The limit file is then invoked with option -l (see [[PAMPA CLASSIFY]] and [[PAMPA CRAFT]]).

## General principle and syntax of a limit file

If you want to create a limit file, you should follow these easy  guidelines:

* Create a text file.
* Each line in the file should comprise one or several of these fields :
     - "OS=" for authorized taxon names  
     - "OX=" for authorized taxids	
     - "GN=" for authorized gene names
     - "PTM=" for authorized PTMs
     - "SeqID=" for authorized sequence identifiers
     - "Deamidation=" for selection of marker names for which deamidation will be applied
     - "Status=" will use only peptide markers with specified status

* Separate multiple elements for a field with commas.

The limit file can comprise an arbitrary number of lines, with each line representing a distinct constraint. The resulting selection is determined by the union of all these constraints.

In the presence of a taxonomy (as is the case with the pre-computed model --mammals), the OS and OX fields become applicable to clades at any taxonomic rank (e.g. genus, family, order). In such instances, the constraint will choose all descendants accordingly. 


## Examples for peptide tables

If you want to limit your search to a specific set of organisms, your file might look like this: 
```
OS= Diceros bicornis, Cervus elaphus, Bos taurus, Equus caballus   
```   

Of course, you can combine constraints to narrow down your search. For instance, limiting the search to markers coming from COL1A2 gives:
```
OS=Diceros bicornis, Cervus elaphus, Bos taurus, Equus caballus GN=COL1A2
```  
This means that the search will focus on markers from COL1A2 within the specified organisms.

Assume now that you want to further refine this selection and  exclude certain PTMs, such as deamidation and  phosporylation. Then you have to add one contraint to authorize only hydroxylation. This gives:
```
OS=Diceros bicornis, Cervus elaphus, Bos taurus, Equus caballus GN=COL1A1 PTM=H
```  



Finally, in the presence of a taxonomy (as is the case with PAMPA light), the OS and OX fields become applicable to clades at any taxonomic rank (e.g. genus, family, order). In such instances, the constraint will choose all descendants accordingly. 

```
OS=Pecora GN=COL1A1
```
This will select all COL1A1 markers for species from the Pecora infraorder. Equivalently, you might have used the taxid of Pecora, with the OX field.
```
OX=35500 GN=COL1A1
```
