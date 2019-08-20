Use the --help argument to get a list of arguments. For example, on Windows:

`CMD.exe --help`

At minimum, the `--idt` (the identification file) and `--rep` (the spectra file repository) arguments must be specified.

If you want to normalize results or use the statistical analysis using the command-line, you must create an experimental design TSV file and place it in the directory with your spectra files (see [Experimental Design](https://github.com/smith-chem-wisc/FlashLFQ/wiki/Experimental-Design) wiki page).

## Windows
To use the FlashLFQ standalone command-line version, run the "CMD.exe" program with command-line arguments. 

Preferably, when specifying a filepath, use the absolute file path inside of quotes.

**Example:**

`CMD.exe --idt "C:\MyFolder\msms.txt" --rep "C:\MyFolder" --ppm 5 --chg false`

## Linux
FlashLFQ is best run in Linux via .NET Core. You can also use Mono, though historically there have been RAM issues. You can run the .NET Core version of FlashLFQ with the "dotnet CMD.dll" command. You will likely not be able to open Thermo .raw files in Linux; you should [convert](https://github.com/smith-chem-wisc/FlashLFQ/wiki/Converting-spectral-data-files-with-MSConvert) them to .mzML before quantifying with FlashLFQ.

NOTE: On Linux, absolute file paths do not currently work. See [Issue #71](https://github.com/smith-chem-wisc/FlashLFQ/issues/71).

**Example:**

`dotnet CMD.dll --idt C:/MyFolder/msms.txt --rep C:/MyFolder --ppm 5 --chg false`