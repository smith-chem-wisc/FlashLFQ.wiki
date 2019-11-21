## Interpreting the Bayesian quantification results
The following is an explanation of each header (i.e., column) in the Bayesian protein quantification output.

**Protein Group** – the name (accession) of the protein.

**Gene** – the gene name(s) of the protein.

**Organism** – the organism the protein came from.

**Control Condition** – this is the condition the quantification is relative to. So for a "normal vs. tumor" analysis, the control condition would be "normal".

**Treatment Condition** – the "tumor" condition in the example above.

**Log2 Fold-Change Cutoff** – this is an estimate of what is considered to be “noise” in terms of a protein’s quantitative change. It’s estimated from the standard deviation in protein measurements between conditions.

**Protein Log2 Fold-Change** – the protein’s log2-transformed fold-change. A log2 fold-change of 1.0 means the protein is doubling in abundance; 2.0 means it’s quadrupling, -1.0 means it’s halving.

**Standard Deviation of Peptide Log2 Fold-Changes** - the standard deviation of the peptide fold-change measurements that the protein fold-change is based on.

**Protein Intensity for Treatment Condition** – a measurement of the intensity of the protein in the treatment condition, based on the peptides observed.

**Number of Peptides** – number of peptides observed that were from this protein, across all data files. Typically, longer and more abundant proteins have more peptides observed.

**Number of Fold-Change Measurements** – the protein’s fold-change is estimated from the peptide abundance measurements that were observed in the control and treatment conditions. This column shows how many comparisons could be made from the data. Sometimes data is missing, especially if the protein is completely missing from one of the conditions.

**List of Fold-Change Measurements Grouped by Peptide** – The actual peptide-level fold-change data that the protein fold-change is based on.

**Posterior Error Probability** – this is the probability that the protein’s change falls below the estimated noise level. For example, 0.1 means the protein is 10% likely to be noise.

**False Discovery Rate** – This is the proportion of false discoveries in the list so far. An false discovery rate (FDR) of 0.05 means that of the proteins listed so far, 5% are estimated to fall below the estimated noise level. A false-discovery rate of 5% is a typical "cutoff" for deciding whether or not a protein's abundance change is worthy of further validation, but you may be more tolerant or more strict. You may of course instead choose to use a posterior error probability cutoff or some other metric instead of an FDR cutoff.