With this option, the input consists of a set of well-defined peptide markers, and the goal is to search a set of target protein sequences for similar peptides. New peptides are discovered through sequence alignment, allowing up to 10% mismatches between peptides. The algorithm also ensures that the new peptides can undergo tryptic digestion and infers new cleavage sites when necessary. Masses are automatically computed. 

```
python3 pampa_craft --homology
   -p PEPTIDE_TABLE [PEPTIDE_TABLE]
                 Peptide table(s) that contain model peptide markers
   -f FASTA      Fasta file for new species
   -d DIRECTORY  Directory containing Fasta files for new species
   -l LIMIT      Limit file that applies to the Fasta sequences.
   -o OUTPUT     Path to the output file (new peptide table)
```

#### Example

```
python3 pampa_craft --homology -p table_A.tsv -f sequences.fasta -o table_B.tsv
```

This command uses peptide markers from table_A.tsv, matches them to amino-acid sequences in sequences.fasta, and generates a new peptide table, table_B, containing markers corresponding to sequences in sequences.fasta. 

#### Peptide table (-p)

This table contains the list of peptide markers that will be used as models to find new markers in new sequences by homology. The format of this table is described in [[Peptide tables]].


#### Target sequences (-f, -d and -l)

[Either -f or -d is required. -l is optional]
The target sequences are the amino-acids sequences in which the new markers are searched. Those sequences can be available either in a (multi-)FASTA file (-f option), or in a directory containing FASTA files (-d option). In both cases, the set of sequences can optionally be _limited_ to a subset of organisms, molecules or sequence identifiers with -l option. 

_Option -f :_ The specified file can contain an arbitrary number of FASTA sequences, coming from various organisms. Refer to the [FASTA sequences](#FASTA-sequences) section for details on the syntax used in FASTA headings.

_Option -d:_ The directory can contain an arbitrary number of FASTA files, following the same requirements as with '-f' option.
Only files with extension _.fa_ or _.fasta_ will be examined. 

_Option -l:_ This option allows to filter the set of FASTA sequences to limit the selection according to the organism (OS=), the taxid (OX=), the gene name (GN=), the sequence identifier (SeqID=). The full description of the syntax is given in section [[Limiting searches]].

#### Output file (-o)

This is the name of the new peptide table created by the program, that contains homologous peptide markers. 


