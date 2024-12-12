![](https://github.com/touzet/pampa/blob/55aeb49bfda3d22bf2275ddcad406c27dcef8bca/img/pampa_logo.png)

**PAMPA (Protein Analysis by Mass Spectrometry for Ancient Species)** is a versatile software suite designed to efficiently manage a wide range of tasks related to peptide markers in ZooMS (Zooarchaeology by Mass Spectrometry).

It has three main components:

* an open format, called  [[peptide tables]], for describing, storing, and sharing peptide markers

* a module to  create and manage peptide markers within this format: [[PAMPA CRAFT]]

* a module for species identification from MALDI spectra, compatible with both MALDI-TOF and MALDI-FT-ICR spectra: [[PAMPA CLASSIFY]]

**What PAMPA does not do:**  it does not handle the standard preprocessing and cleaning of MS spectra (calibration, replicates, deisotoping). These steps should be carried out by external scripts.

### Table of contents

* [[Peptide tables]]
* [[FASTA sequences]]
* [[PTMs]]
* [[Mass spectra]]

We recommend starting by reviewing the general formats and definitions introduced in the [[peptide tables]] page, as they cover fundamental concepts shared across both scripts.  Afterwards, you may refer to the comprehensive documentation of  [[PAMPA CLASSIFY]] and [[PAMPA CRAFT]] for more in-depth details.