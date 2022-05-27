ImageQC - a tool for the medical physicist in Quality Control of medical images.
Tests for CT, Xray, MR and nuclear medicine (planar, SPECT, PET) are implementet. Also some vendor QC reports can be read to extract data. 

The goal is to implement the tests quite flexible with visualization options to facilitate troubleshooting and the possibilities to automate repetitive tasks with a customizable output. Templates can be created to save which parameters to use, which tests to perform on which image in the list, what to output to which txt file (or just to clipboard). This saves us time in analysis, make constancy testing possible and increase reproducibilty and reduce manual input errors. In addition the software include options to rename the cryptic DICOM files and sort these in and out of folders. Also extracting data from some constancy vendor tests is available as an automated task from v1.9.

Use the sidebar to navigate to the different wiki-pages.

NB: ImageQC is currently coded in IDL, but convertion to Python has started and hopefully the first Python version will be available in ~december 2022.

![image](https://user-images.githubusercontent.com/16964680/132755262-d58ebbb3-af59-4d2f-8da5-5e24fce85565.png)