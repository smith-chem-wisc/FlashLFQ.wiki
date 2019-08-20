FlashLFQ supports reading .mzML and Thermo .raw file formats. If you are using another vendor's format, you can convert to .mzML using [ProteoWizard's MSConvert software](http://proteowizard.sourceforge.net/download.html). This Wiki page describes the MSConvert settings you should use so that the data can be run through FlashLFQ. Note that .mgf files do not contain MS1-level spectral data and cannot be used for quantification by FlashLFQ.

1. Add files via the "Browse" button. You may need to click "Add" once you have selected your files.
2. Under "Filters", select "Peak Picking". This centroids the spectral data. The vendor algorithm is fine, unless you have Waters data. If you have Waters data, select CWT for the algorithm. Make sure MS Levels is set to "1 - ". Click "Add". Make sure peakPicking is the first filter in the list (you can drag and drop to make sure it is the first).
3. Make sure the "Output Format" is set to mzML.
3. Click "Start".

Some notes:
* FlashLFQ cannot read numpress compressed data. Do not select these options.
* The screenshot below is from MSConvert version 3.0.10922.

<p align="center">
  <img width="500" src="https://user-images.githubusercontent.com/24705713/63366401-446f1f80-c33f-11e9-8685-1f2e22c6fec5.png">
</p>