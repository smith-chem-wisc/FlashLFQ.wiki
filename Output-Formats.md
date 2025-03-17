# QuantifiedPeaks

Contains a list of all peak traces identified by FlashLFQ. The same peptide may be listed as multiple peaks for the same file

**Column Descriptions**

- **File Name** – Name of the file from which the data was obtained.
- **Base Sequence** – The peptide sequence without modifications.
- **Full Sequence** – The peptide sequence with modifications, if any.
- **Protein Group** – List of protein accession numbers associated with the peptide.
- **Organism** – The organism from which the protein originates.
- **Peptide Monoisotopic Mass** – The calculated monoisotopic mass of the peptide.
- **MS2 Retention Time** – The retention time in seconds of the peptide's MS2 ID (PSM)
- **Precursor Charge** – The charge state of the precursor ion that was selected for MS2.
- **Theoretical MZ** – The calculated mass-to-charge (m/z) ratio of the peptide precursor.
- **Peak Intensity** – The intensity of the detected peak. Calculated by summing the intensities of the isotope peaks in the Apex scans
- **Peak RT Start** – The retention time at which the peak starts.
- **Peak RT Apex** – The retention time at which the peak reaches its highest intensity.
- **Peak RT End** – The retention time at which the peak ends.
- **Peak MZ** – The observed mass-to-charge ratio of the detected peak.
- **Peak Charge** – The highest intensity charge state of the detected peak.
- **Num Charge States Observed** – The number of different charge states detected for the peptide.
- **Peak Detection Type** – The method used to detect the peak (e.g., MSMS, MBR).
- **PIP Q-Value** – The Q-Value for peaks identified using peptide-identity-propagation (PIP, synonymous with MBR)
- **PIP PEP** – The posterior error probability (PEP) based Q-value for peaks that were identified using PIP 
- **PSMs Mapped** – The number of peptide-spectrum matches mapped to this peak
- **Base Sequences Mapped** – The number of base sequences mapped to this peak
- **Full Sequences Mapped** – The number of full sequences mapped to this peak
- **Peak Split Valley RT** – The retention time at which a peak split occurs.
- **Peak Apex Mass Error (ppm)** – The mass error in parts per million (ppm) of the most-abundant isotope peak at the peak apex.
- **Decoy Peptide** – A flag indicating whether the peptide is from a decoy database (`True`/`False`).
- **Random RT** – A flag indicating if the retention time assignment used for PIP was random (`True`/`False`). 'True' indicates that this was a peak-decoy used for calculating PIP Q-Values


# QuantifiedPeptides
**Column Descriptions**

# QuantifiedProteins.tsv