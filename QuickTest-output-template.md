A default setup for which results to export when using QuickTest templates is defined, but this is customizable by creating additional QuickTest output templates. Reach the QuickTest output manager from the Settings menu or from the ![image](https://user-images.githubusercontent.com/16964680/68898365-96052b80-072f-11ea-8fb9-c8a7bb9ba1e9.png)-buttons. Which output template to use is defined in the parameter-sets.

![image](https://user-images.githubusercontent.com/16964680/107221777-61585080-6a14-11eb-8ee2-5ca3410d4d69.png)

"Alternative" - refers to which alternatives (mostly just one) are available for this test (the column headers will change)

"Columns" - is a list of the columns to include

"Calculation" - can be set to (=, Min, Max, Avg, Std, Max abs) = means that the numbers are copied from the specified column(s) of the table Min find the minimum value of the specified column(s) and so forth

"Pr img or series" - define whether the calculation should be per image (f.x. the average of column 4,5,6,7 for that image) or pr series (f.x. the maximum of column 4,5,6,7 for all images in the same CT series).

"Description" - is just a userdefinable text that will be the header of the output (if the header is included). This is most valuable when setting up and testing the templates with real data. There will be a suffix _imgXX or _seriesXX to these columns.

In addition DICOM info from any DICOM tag can be defined here. If the header info test is active for one or more images this additional DICOM information will be sent to the output file (or to clipboard).