## General Settings
**PPM Tolerance** - The mass tolerance in parts per million for finding mass spectral peaks in spectra corresponding to the input identifications. This is the mass tolerance for both MS/MS identified species and match-between-run species. A mass tolerance of 5-10ppm is typical for Orbitrap instruments.

**Normalize Intensities** - This option corrects systematic intensity errors introduced by instrument drift, sample preparation, etc. There are many types of normalization (see [review](https://doi.org/10.1093/bib/bbw095)). FlashLFQ uses a median-center normalization, which sets the the median peptide fold-change between any two samples to zero. The central assumption of this type of normalization (and most types of normalization) is that most proteins do not change in abundance between samples. If you expect most of your proteins to be changing in abundance, such as in certain types of pulldown experiments, then FlashLFQ's normalization may not be appropriate for your experiment. You may need to quantify peptides with FlashLFQ, normalize with separate software, and then re-import your quantitative results to FlashLFQ for statistical analysis. See the [normalization](https://github.com/smith-chem-wisc/FlashLFQ/wiki/Intensity-Normalization) page for more info. For most experiments, this option is recommended to be enabled.

**Match Between Runs** - In LC-MS/MS experiments, the mass spectrometer often cannot fragment all species eluting from the column simply because of time constraints. This leaves some number of species unfragmented and unidentified. Match-between-runs is a strategy which identifies these eluting species from their retention time and isotopic envelopes. If a species was fragmented and identified in one run, that identification can be mapped onto other runs in which that species was not identified. Generally, these identifications are less reliable than their MS/MS-identified counterparts, but are fairly accurate. You may want to leave this option off because of runtime constraints, or if you prefer precise quantification with a higher number of missing values. This setting is generally recommended to be enabled.

**Use shared peptides for protein quantification** - Some peptide sequences can be shared between proteins. In this case, if a peptide is changing in abundance by a large amount, it is not clear which protein is changing. Most analyses do not use shared peptides for quantification for this reason. One caveat to this setting is that FlashLFQ only knows about the proteins that are input along with the identification. Some search programs (e.g., Morpheus) only report a single protein (or a subset of their parent proteins) per peptide. In these cases, peptides are sometimes inappropriately marked as "not shared" when they should technically be marked "shared". 

**Bayesian Protein Fold-Change Analysis** - 

**Control Condition** - 

**Fold-change cutoff** - 

## **Advanced Settings**

**Integrate Peak Areas** - 

**Only quantify identified charge** - 

**Require MS/MS identification in condition** - 

**Isotope PPM tolerance** - 

**Number of isotopes required** - 

**Maximum MBR window (minutes)** - 

**MCMC Iterations** - 

**MCMC Random Seed** - 
