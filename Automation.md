Constancy tests have a repetitive nature. The Automation-template option is created to facilitate an effective analysis to minimize time spent on repetitive tasks. 

As automation templates are defined they will appear in the list of templates when using the "Open files with automation template" option. ![Open with automation](https://user-images.githubusercontent.com/16964680/39289441-7278996c-492c-11e8-9475-a19030d692c1.png)

![image](https://user-images.githubusercontent.com/16964680/107222282-01ae7500-6a15-11eb-8567-343b78f055ff.png)

The Automation template manager can be found from the Settings-menu or the gears-buttons.

![image](https://user-images.githubusercontent.com/16964680/79859101-c3d25880-83d0-11ea-8646-716df492aa4a.png)

In brief how we use ImageQC to automate analysis of constancy-tests in Stavanger:

For each lab: 
 * the images are automatically sent to a specified path via PACS to a separate DICOM server [Conquest](https://ingenium.home.xs4all.nl/dicom.html).
 * an automation template is specified in ImageQC where all tests are automated and results are sent to txt files
 * these txt-files can work as a data-source in Excel or Power BI. We use Power BI to create and publish reports that become available to all involved on our intranet.

When performing the analysis:
 * automation templates (one for each lab) are selected
 * for each template new images is found from the path specified in the template and sorted by acquistion date
 * if a specified sorting of the images is defined in the automation-template, this will enable the same sorting for each date
 * the analysis for each acquisition date will be performed given the specified [parameter-set](https://github.com/EllenWasbo/ImageQC/wiki/Parameter-set) and [QuickTest](https://github.com/EllenWasbo/ImageQC/wiki/QuickTest)-template
 * analysed files can automatically be placed in an Archive folder with one subfolder for each date
 * the results are appended to a txt file or if this txt file is not specified the user will be prompted to paste results from clipboard to txt-file or Excel-spreadsheet.

## Automatic routing of images
Constancy tests are defined for each lab with a specified test-patient and test-protocol. To get the DICOM files available the images are sent automatically to a path that ImageQC can reach. To do this we send the images via PACS.

### Autorouting from PACS
We serve two centers that used to have different PACS with different options on how to automatically forward images. For one of the PACS systems (Carestream) we had a standard patient name to trigger automatic forwarding. For the other PACS system (Siemens) we had a standard Referring Physician name to trigger the automatic forwarding. We already use automated forwarding from PACS to [OpenREM](https://openrem.org/). We could probably send the images to the Conquest server directly, but then each modality would need to be set up to do that and maintained. To us it was easier to go via PACS which always will be set up on all modalities. Now both centers have switched to Sectra PACS and autoforwarding is based on worklist and we have defined a exam code for constancy tests and one patient defined in RIS to schedule these test. The worklist also autoforward based on protocol description and a few predefined trigger-words. Another solution might be to set up for query-retrieve PACS.

### Setup on Conquest server
When using the autorouting from PACS to Conquest server: The dicom.ini file was adjusted to forward images having the specified trigger patient name or referring physician name. The dicom.ini was setup to create folders named equal to the Patient ID. We try to let the ID describe the equipment (e.g. 'CT lab1','X lab5'). Here are the extra importconverters we defined:

`# If patientname starts with Konstanstest, make directory with name=PatientID and save images to this folder, then destroy the input`

`ImportConverter0  = ifequal "%V0010,0010[0,11]","KONSTANSTEST"; {mkdir C:\conquestdicomserver\data\Konstanskontroller\%i\; save to C:\conquestdicomserver\data\Konstanskontroller\%i\%o.dcm;destroy;}`

`# If referring physician (DICOM tag 00008,0090) is Konstanstest.... like above\`

`ImportConverter1  = ifequal "%V0008,0090","Konstanstest"; {mkdir C:\conquestdicomserver\data\Konstanskontroller\%i\; save to C:\conquestdicomserver\data\Konstanskontroller\%i\%o.dcm; destroy;}`

`# Extra because these filters are case sensitive and there are two options for the name format coming from the modalities`

`ImportConverter1a  = ifequal "%V0008,0090","KONSTANSTEST"; {mkdir C:\conquestdicomserver\data\Konstanskontroller\%i\; save to C:\conquestdicomserver\data\Konstanskontroller\%i\%o.dcm; destroy;}`

## Automation templates in ImageQC
Similar equipment with the same type and number of images could use the same QuickTest template and parameter set. Then an automation template is specified for each equipment.

### Result files
For each equipment one could specify a target-text file for the output or just paste from clipboard to Excel-file. In Excel one could create templates with extra calculations and plots to watch the trends as time goes. These Excel-templates could be reused for similar equipment. I Stavanger we have moved on to use Power BI for calculating and displaying the results.

### Walk-trough on how to setup automation template from scratch
* Acquire the images supposed to be in the image set for the lab.
* Open the images in ImageQC
* Go to Settings -> automation templates: Create an empty automation template by adding (+) and naming the template.
* Define station name and image path and save the template.
* Go back to the main window and look for DICOM-header data that can be used to sort the images in a unique order. Use the sort button (A-Z) above the file-list. When you are satisfied with the sorting save this sorting to the automation template via the option in the sort window or recreate the sort-pattern in Settings -> Automation templates.
* Decide which tests should be performed: Turn on the MultiMark option and select the test tabs and then mark the images (right click in file list) to be analysed with the selected test tab. When satisfied with your selection - save the selection as an QuickTest template.
* Decide which parameters to be used.
* Select transpose table for the Export (find this option in the upper right corner).
* Save the settings/parameters as a new parameter set. This could be reused for similar labs/setups.
* Settings -> Automation templates: Select your automation template and define the parameter set, QuickTest template and a txt file for the results.
* Test the automation template and the output to the results file.
* Customize the output using the QuickTest Output manager if needed.
* When satisfied - empty the resultsfile (txt) and turn on Archive in the automation template. Run the template and wait for more images to come.


