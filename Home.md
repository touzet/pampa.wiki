![](https://github.com/touzet/pampa/blob/a759ce89d135a691a0ea604a5d039c7916d5d3e2/img/pampa_logo.svg)

**PAMPA (Protein Analysis by Mass Spectrometry for Ancient Species)** is a software suite designed for working with peptide markers and MS spectra in ZooMS (Zooarchaeology by Mass Spectrometry).

It has three main components:

* an open format, called  [[peptide tables]], for describing, storing, and sharing peptide markers

* a script, called [[PAMPA CRAFT]], to  create and manage peptide markers within this format: 

* a script, called [[PAMPA CLASSIFY]],  for species identification from MS spectra, compatible with both MALDI-TOF and MALDI-FT-ICR spectra: 

**What PAMPA does not do:**
It does not handle the standard preprocessing and cleaning of MS spectra (calibration, replicates, deisotoping). These steps should be carried out by external scripts.

### Table of contents

* [[Peptide tables]]
* [[PAMPA CLASSIFY]]
* [[PAMPA CRAFT]]
     -  [[PAMPA CRAFT: Fillin]]
     -  [[PAMPA CRAFT: Homology]]
     -  [[PAMPA CRAFT: Allpeptides]]
     -  [[PAMPA CRAFT: Deamidation]]
     -  [[PAMPA CRAFT: Selection]]
* [[FASTA sequences]]
* [[PTMs]]
* [[Mass spectra]]
* [[Taxonomy]]
* [[Limiting searches]]

We recommend starting by reviewing the general format and definition of [[Peptide tables]], as it covers fundamental concepts shared across both scripts.  Afterwards, you may refer to the comprehensive documentation of  [[PAMPA CLASSIFY]] and [[PAMPA CRAFT]] for more in-depth details.