Constancy tests have a repetitive nature. The Automation-template option is created to facilitate an effective analysis to minimize time spent on repetitive tasks.

The following can be specified in the automation template:
* Path where the images are located
* Sorting of the images found in the path based on information from the DICOM-header
   * Always sorted by acquistion date as first level
* Option to include images in subfolders
* Option to include last date images only - based on file creation date (not necessarily equal to acquisition date)
* [Parameterset](https://github.com/EllenWasbo/ImageQC/wiki/Parameterset) to use with the images
* [QuickTest](https://github.com/EllenWasbo/ImageQC/wiki/QuickTest) template to use on the images for each acquisition date found in the image-set matching the previous selections
* If QuickTest template is not specified - all images matching the previous selections will open
* Path for result-file (txt) to add the exported results for each aquistion date in image-set
   * If QuickTest template is not specified this path is ignored
   * If QuickTest template is specified, but path is empty the program will stop between each acquisition date to give the oportunity to paste the results from clipboard into Excel or txt-file manually.
* Option to automatically move analysed images to folder \Archive\<aquisition date>

## How we use this at our location (Stavanger University Hospital)
(PS - this is per se the intention - a full test of the workflow is not yet finished).
Constancy tests are defined for each imager with a specified test-patient and test-protocol. To get the DICOM files available the images are sent automatically to a path that ImageQC can reach. To do this we send the images via PACS.

### Setup on PACS
We serve two centers with different PACS and they have different options on how to automatically forward images. For one of the PACS systems we have a standard patient name to trigger automatic forwarding. For the other PACS system we have a standard Referring Physician name to trigger the automatic forwarding. We already use automated forwarding from PACS to OpenRem so that is why we use this via PACS option. We could probably send the images to the conquest server directly, but as for now we don't. 

### Setup on Conquest server
The dicom.ini file is adjusted to forward images having the specified trigger patient name or referring physician name. The path is now a path that can be reached by both the Conquest server and ImageQC. The dicom.ini is setup to create folders named by the Patient id. We try to let the ID describe the equipment (e.g. 'CT lab1','X lab5')

### Automation templates in ImageQC
Similar equipment with the same type and number of images could use the same QuickTest template. Then an automation template is specified for each equipment.

### Result files
For each equipment have text file and an Excel-file. The text-file recieves the results and these are pasted into Excel where plots are updated. We make Excel-templates that could be reused for similar equipment.

## Walk-trough on how to setup automation template from scratch
* Acquire the images supposed to be in the image set for the lab.
* Open the images in ImageQC
* Decide which tests should be performed and the parameters to be used (default-settings).
* Select transpose table for the Export.
* Save a new parameter set. This could be reused for similar labs/setups.
* Look for DICOM-header data that can be used to sort the images in a unique order. See the available sorting parameters through the edit parameters option.
* Create an automation template with this sorting with last date images only, and the newly created parameter set.
* Test the template to check the sorting working as expected.
* Define and save the QuickTest template.
* Test the output of the QuickTest template (include headers for the export to establish the headers of the output).
* When satisfied with the QuickTest template - edit the automation template by including the QuickTest template selection.
* When the automation template is established the last date option might be removed and one could have a .txt file for the results and use the Archive option.
