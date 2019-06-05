A default setup for which results to export when using QuickTest templates is defined, but this is customizable by creating additional QuickTest output templates. Reach the QuickTest output manager from the Settings menu or from the [Parameterset-manager dialogue](https://github.com/EllenWasbo/ImageQC/wiki/Parametersets).

![image](https://user-images.githubusercontent.com/16964680/48353614-27127400-e690-11e8-94ed-8a2912108a7c.png)

Which output template to use is defined in the parameter-sets. Both template managers can be reached from the Settings-menu.

![image](https://user-images.githubusercontent.com/16964680/49792175-57ead500-fd32-11e8-8c25-6f486e503f6a.png)

"Alternative" - refers to which alternatives (mostly just one) are available for this test (the column headers will change)

"Columns" - is a list of the columns to include

"Calculation" - can be set to (=, Min, Max, Avg, Std, Max abs) = means that the numbers are copied from the specified column(s) of the table Min find the minimum value of the specified column(s) and so forth

"Pr img or series" - define whether the calculation should be per image (f.x. the average of column 4,5,6,7 for that image) or pr series (f.x. the maximum of column 4,5,6,7 for all images in the same CT series).

"Description" - is just a userdefinable text that will be the header of the output (if the header is included). This is most valuable when setting up and testing the templates with real data. There will be a suffix _imgXX or _seriesXX to these columns.