You may customize the output from the QuickTest. This is done either from the Settings menu or from the link to the manager in the Parameter-set manager.
Which output-template to use can be defined for each modality in the parameter set.

For each modality with a QuickTest option (numbered tests) one can define templates. For each template you can for each available test define one or more outputs.

"Alternative" - refers to which alternatives (mostly just one) are available for this test (the column headers will change)

"Columns" - is a list of the columns to include

"Calculation" - can be set to (=, Min, Max, Avg, Std, Max abs)
= means that the numbers are copied from the specified column(s) of the table
Min find the minimum value of the specified column(s)
and so forth

"Pr img or series" - define whether the calculation should be per image (f.x. the average of column 4,5,6,7 for that image) or pr series (f.x. the maximum of column 4,5,6,7 for all images in the same CT series).

"Description" - is just a userdefinable text that will be the header of the output (if the header is included). This is most valuable when setting up and testing the templates with real data. There will be a suffix _imgXX or _seriesXX to these columns.


