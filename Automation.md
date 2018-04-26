Constancy tests have a repetitive nature. The Automation-template option is created to facilitate an effective analysis to minimize time spent on repetitive tasks.

In the automation template the following can be specified:
* Path where the images are located
* Sorting of the images found in the path based on a selection information from the header
 * Always sorted by acquistion date as first level
* Including images in subfolders
* Only including last date images - based on file creation date
* [Parameterset](https://github.com/EllenWasbo/ImageQC/wiki/Parameterset) to use with the images
* [QuickTest template](https://github.com/EllenWasbo/ImageQC/wiki/QuickTest_template) to use on the images
 * If QuickTest template is not specified - all images matching the previous selections will open (all acquisition dates)
* Path for result-file (txt) to append the exported results for each aquistion date in image-set
 * If QuickTest template is not specified this path is ignored
 * If QuickTest template is specified, but path is empty the program will stop between each acquisition date to give the oportunity to paste the results from clipboard into Excel or txt-file manually.
* Option to automatically move analysed images to folder \Archive\<aquisition date>