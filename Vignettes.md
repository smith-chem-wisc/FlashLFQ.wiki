`**This page is under construction.**`

This page will walk you through using the FlashLFQ graphical user interface (GUI) with a standard set of files we have provided.

First, click [this link](https://github.com/smith-chem-wisc/FlashLFQ/releases/latest) to view the latest release of FlashLFQ. Download FlashLFQ by clicking "FlashLFQ.zip" and extract the files to a folder:
https://github.com/smith-chem-wisc/FlashLFQ/releases

Then, download the vignette files:
https://uwmadison.box.com/s/w9bifgj7q8kwn9019r3b8u2y19n7hd2h

There are two spectra files in Thermo .raw format: `09-04-18_EcoliSpikeInSingleShot1x.raw` and `09-04-18_EcoliSpikeInSingleShot2x.raw`. The first file is a sample consisting of a mixture of _E. coli_ and human (K562 cell line) lysate, digested with trypsin. The second sample is similar, except that the amount of _E. coli_ lysate is double that of the first sample. If FlashLFQ does its job, then you should see _E. coli_ peptides/proteins doubling in abundance, with human proteins staying constant (with a bit of noise).

We will provide FlashLFQ with a list of peptides identified in the samples. FlashLFQ will quantify those peptides, then  quantify the proteins associated with those peptides. The peptides were identified with [MetaMorpheus](https://github.com/smith-chem-wisc/MetaMorpheus).

In the FlashLFQ folder, open GUI.exe. You should see a screen like this:
![](https://user-images.githubusercontent.com/24705713/63277273-a742b700-c26a-11e9-8494-da7789fc08f2.png)

On the left hand side, navigate to "Identifications". Find the `AllPSMs.psmtsv` file in the `FlashLFQVignette\MetaMorpheus Search Results\Task1-SearchTask` folder. Drag and drop this file into the FlashLFQ program. Your screen should now look like this:
![](https://user-images.githubusercontent.com/24705713/63277214-8f6b3300-c26a-11e9-827f-8e8e6b23ca37.png)

Navigate to the Spectra tab on the left. Drag and drop the two .raw spectra files into FlashLFQ. Your screen should look like this:
![](https://user-images.githubusercontent.com/24705713/63277264-a3169980-c26a-11e9-89f1-a168661a4ba9.png)

You will now need to specify the experimental design. This is needed to perform the normalization and statistical analysis steps in FlashLFQ. It also helps match-between-runs. If you do not want use these features of FlashLFQ, you can skip the experimental design step. 
![](https://user-images.githubusercontent.com/24705713/63197639-f6f06b00-c03d-11e9-912d-077cd03611ec.png)

Specify the settings below.
![](https://user-images.githubusercontent.com/24705713/63277370-d527fb80-c26a-11e9-8498-aad874eb48fb.png)

Click the "Run FlashLFQ" button.
![](https://user-images.githubusercontent.com/24705713/63197661-0079d300-c03e-11e9-9049-a626fa76bfbd.png)

After a couple of minutes, FlashLFQ should finish and you should have a list of quantified peptides and proteins, along with statistical significance for the protein fold-changes.
**TODO**

The output folder contains a list of FlashLFQ's settings in a file called `FlashLfqSettings.toml` It is a plain text file that can be edited in, for example, Notepad. At some point, you may wish to reproduce someone else's quantitative analysis (or someone may wish to reproduce yours). This settings file provides a means to do so.
![](https://user-images.githubusercontent.com/24705713/63197670-0a033b00-c03e-11e9-8893-30feafa5a0b2.png)