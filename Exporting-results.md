Data in tables, plots and DICOM header data can by exported by the copy-to-clipboard function using the copy-button ![](https://github.com/EllenWasbo/ImageQC/blob/master/images/copy.bmp). The data can be pasted directly into Excel. See also more advanced export settings using [QuickTestOutput](https://github.com/EllenWasbo/ImageQC/wiki/QuickTestOutput-template).

The export settings (upper right corner) define the decimal mark. 

For the tables the headers can be included in the export or not (paste directly into pre-formattet excel worksheets). The tables can also be transposed (rows to columns). These options can be saved together with the [parameterset](https://github.com/EllenWasbo/ImageQC/wiki/Parametersets).

An extract of the DICOM header data is saved to memory when loading images. This header-extract can be exported as a table (copy-to-clipboard button in the lower left corner) with options to customize templates for this export. mAs-profile (zposition and mAs) for CT is set as a default template as this is very useful when inspecting AEC functionalities with phantoms (or patients).
