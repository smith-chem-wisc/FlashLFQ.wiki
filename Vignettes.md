This page will walk you through using the FlashLFQ graphical user interface (GUI) with a standard set of files we have provided.

First, click [this link](https://github.com/smith-chem-wisc/FlashLFQ/releases/latest) to view the latest release of FlashLFQ. Download FlashLFQ by clicking "FlashLFQ.zip" and extract the files to a folder. You do not need to install anything; just open FlashLFQ by starting GUI.exe.

Then, download the vignette files:
https://uwmadison.box.com/s/w9bifgj7q8kwn9019r3b8u2y19n7hd2h

There are two spectra files in Thermo .raw format: `09-04-18_EcoliSpikeInSingleShot1x.raw` and `09-04-18_EcoliSpikeInSingleShot2x.raw`. The first file is a sample consisting of a mixture of _E. coli_ and human (K562 cell line) lysate, digested with trypsin. The second sample is similar, except that the amount of _E. coli_ lysate is double that of the first sample. If FlashLFQ does its job, then you should see _E. coli_ peptides/proteins doubling in abundance, with human proteins staying constant (with a bit of noise).

We will provide FlashLFQ with a list of peptides identified in the samples. FlashLFQ will quantify those peptides, then  quantify the proteins associated with those peptides. The peptides were identified with [MetaMorpheus](https://github.com/smith-chem-wisc/MetaMorpheus).

In the FlashLFQ folder, start `GUI.exe`. You should see a screen like this:
<p align="center">
  <img width="600" src="https://user-images.githubusercontent.com/24705713/63293913-b5a2ca00-c28e-11e9-93e1-e389b830c422.png">
</p>

On the left hand side, navigate to "Identifications". Find the `AllPSMs.psmtsv` file in the `FlashLFQVignette\MetaMorpheus Search Results\Task1-SearchTask` folder. You can either drag-and-drop this file into the FlashLFQ program or click the "Add Identifications" button to browse to it. Once you've added the identification file, your screen should now look like this:
<p align="center">
  <img width="600" src="https://user-images.githubusercontent.com/24705713/63293831-960ba180-c28e-11e9-9e1d-886d71f30f3f.png">
</p>

Navigate to the Spectra tab on the left. Add the two .raw spectra files into FlashLFQ by drag-and-drop or browsing via the "Add Spectra" button. A window asking you to accept Thermo's licence to use its RawFileReader software may appear. RawFileReader is used by FlashLFQ to read Thermo .raw files in their native form. Accept the licence to continue.

Your screen should look like this:
<p align="center">
  <img width="600" src="https://user-images.githubusercontent.com/24705713/63293900-ade32580-c28e-11e9-9a03-df7d0241b766.png">
</p>

You will now need to specify the experimental design. This is needed to perform the normalization and statistical analysis steps in FlashLFQ. It also helps match-between-runs. If you do not want use these features of FlashLFQ, you can skip the experimental design step.

The cells under "Condition", "Sample", "Fraction", and "Replicate" are editable. FlashLFQ's statistical analysis determines the change in protein abundance between conditions. In this analysis, we want to determine the change in protein abundance between the "Ecoli 1x" sample and the "Ecoli 2x" sample. Thus, we will define these two conditions, with one sample per condition. Change the `SingleShot1x` file's condition to something like "Ecoli 1x" and the `SingleShot2x` file's condition to something like "Ecoli 2x". Change both sample numbers to "1" (meaning that they are sample #1 of their respective conditions).

Your screen should look like this:
<p align="center">
  <img width="600" src="https://user-images.githubusercontent.com/24705713/63293907-b20f4300-c28e-11e9-90ee-cda37f4fb70e.png">
</p>

Navigate to "Settings" on the left. This is the area that specifies FlashLFQ's run settings. In this analysis, we will perform intensity normalization, match-between-runs, and the Bayesian statistical analysis. Check these boxes. The "Control Condition" is the condition to quantify the change in protein abundance relative to; in this case, we want to know which proteins are changing in the 2x sample relative to the 1x sample, so we will select the "Ecoli 1x" condition as the control. The fold-change cutoff in log2 units is what is considered to be "noise" (biological and technical). You can specify this manually or have FlashLFQ determine a cutoff for you. I have chosen a manual cutoff of 0.2 here.

Your screen should look like this:
<p align="center">
  <img width="600" src="https://user-images.githubusercontent.com/24705713/63293890-a885db00-c28e-11e9-99a8-6d7ecea61950.png">
</p>

Finally, navigate to the "Run" tab on the left. An output directory should be specified, but if you would like to change it you may do so. Then click the "Run FlashLFQ" button.
<p align="center">
  <img width="600" src="https://user-images.githubusercontent.com/24705713/63293876-a28ffa00-c28e-11e9-9458-a9c82ef32859.png">
</p>

After a couple of minutes, FlashLFQ should finish.
<p align="center">
  <img width="600" src="https://user-images.githubusercontent.com/24705713/63293864-9dcb4600-c28e-11e9-950c-fd6b0ce5dde7.png">
</p>

In the output folder, you should have a list of quantified chromatographic peaks, peptides, and proteins (along with statistical significance for the protein fold-changes).
<p align="center">
  <img width="600" src="https://user-images.githubusercontent.com/24705713/63278683-5ed8c880-c26d-11e9-9a05-f5a9e405e461.png">
</p>

The output folder contains a list of FlashLFQ's settings in a file called `FlashLfqSettings.toml` It is a plain text file that can be edited in, for example, Notepad. At some point, you may wish to reproduce someone else's quantitative analysis (or someone may wish to reproduce yours). This settings file provides a means to do so.
<p align="center">
  <img width="600" src="https://user-images.githubusercontent.com/24705713/63197670-0a033b00-c03e-11e9-8893-30feafa5a0b2.png">
</p>


There are many ways to analyze FlashLFQ's quantitative output. A few examples are provided here. Plots were generated using OriginLab.

**Volcano plot**:
<p align="center">
  <img width="500" src="https://user-images.githubusercontent.com/24705713/63362619-be9ba600-c337-11e9-965d-da299450034f.PNG">
</p>

**Fold-change boxplots** (only proteins with >1 fold-change measurement were plotted):
<p align="center">
  <img width="500" src="https://user-images.githubusercontent.com/24705713/63281860-3d7adb00-c273-11e9-80af-9b6ac82219f8.PNG">
</p>

**Sensitivity vs. Specificity curve** (only proteins with >1 fold-change measurement were plotted):
<p align="center">
  <img width="500" src="https://user-images.githubusercontent.com/24705713/63362607-bba0b580-c337-11e9-9175-e0a4c968c5d6.PNG">
</p>

## Further reading
* Learn [how FlashLFQ's Bayesian protein quantification works](https://github.com/smith-chem-wisc/FlashLFQ/wiki/Bayesian-Protein-Fold-Change-Analysis)
* Learn [what each column in the Bayesian fold-change analysis file means](https://github.com/smith-chem-wisc/FlashLFQ/wiki/Interpreting-Results)