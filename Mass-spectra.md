PAMPA is designed to handle  MS mass spectra, such as MALDI-TOF or MALDI-FT ICR spectra.
Note that spectra must undergo mandatory deisotoping and calibration steps before being processed by PAMPA.

## Recognized formats

There a three accepted formats: CSV, MGF and mzML.

**CSV format :**  It consists of two columns. The first column is designated for mass (m/z), and the second column records intensity (I). Columns are separated by either a comma (',') or a semicolon (';'). Each file contains one spectrum. The initial row serves as the header. Name of the file : .csv or .CSV

**MGF format :** This is the Mascot Generic Format. Name of the file : .mgf or .MGF

**mzML format :** see https://www.psidev.info/mzML.  With this format, a single file can contain several spectra. Name of the file: .mzML


    

