Constancy controls have a repetitive nature. The Automation-template option is created to facilitate an effective analysis to minimize time spent on repetitive tasks. 

When automation templates are defined they will appear in the list of templates when using the "Open files with automation template" option. ![Open with automation](https://user-images.githubusercontent.com/16964680/39289441-7278996c-492c-11e8-9475-a19030d692c1.png)

![image](https://user-images.githubusercontent.com/16964680/107222282-01ae7500-6a15-11eb-8567-343b78f055ff.png)

The Automation template manager can be found from the Settings-menu or any of the gears-buttons.

![image](https://user-images.githubusercontent.com/16964680/107222628-741f5500-6a15-11eb-9f67-7012a6ea1063.png)

In brief how we use ImageQC to automate analysis of constancy controls in Stavanger:

 * the images from the constancy tests are automatically sent to a separate DICOM server [Conquest](https://ingenium.home.xs4all.nl/dicom.html). This is done either via PACS or sent directly to the target DICOM server. When sent via PACS we have set up a automatic forward filter. The DICOM server capture the images and form our image pool.
 * In ImageQC we trigger sorting the images from the image pool into their respective folders based on the station name and optionally another DICOM criterion. The files will also be renamed <station name>_<patientID>_<date>_<time>_<seriesname>_<seriesNmb>_<imgNmb>. If no template is defined yet the files will just be renamed and placed directly in the image pool folder. 
 * Then the automation templates are run and results are sent to txt files.
 * The resulting txt-files can work as a data-source for e.g. Excel or Power BI. We use Power BI to create and publish reports that become available to all involved on our intranet.

What happens during the automatic analysis in ImageQC:
 * for each selected automation template new images is found from the path specified in the template and sorted by acquisition date
 * if a specified sorting of the images is defined in the automation-template, this will enable the same sorting for each date
 * the analysis for each acquisition date will be performed given the specified [parameter-set](https://github.com/EllenWasbo/ImageQC/wiki/Parameter-set) and [QuickTest](https://github.com/EllenWasbo/ImageQC/wiki/QuickTest)-template
 * analysed files can automatically be placed in an Archive folder with one subfolder for each date
 * the results are appended to a txt file or if this txt file is not specified the user will be prompted to paste results from clipboard to txt-file or Excel-spreadsheet. The format of this output is specified in the [QuickTest Output](https://github.com/EllenWasbo/ImageQC/wiki/QuickTest-output-template)-template via the Parameter set.
 * there is also an option for non-image input like vendor test reports. These will not be imported and sorted as the DICOM images and one will have to place these reports in the input folder for the specific equipment manually or with some sort of auto-transfer. Per se this option is available for GE Xray QAP reports. There is a plan to expand this for other types of vendor specific reports in the future.

## Automatic routing of images
Constancy controls are defined for each lab with a specified test-patient and test-protocol. To get the DICOM files available the images are sent automatically to a path that ImageQC can reach. To do this we send the images via PACS.

### Autorouting from PACS
We serve two centers that used to have different PACS with different options on how to automatically forward images. For one of the PACS systems (Carestream) we had a standard patient name to trigger automatic forwarding. For the other PACS system (Siemens) we had a standard Referring Physician name to trigger the automatic forwarding. We already use automated forwarding from PACS to [OpenREM](https://openrem.org/). We also have the option to send the images to the Conquest server directly, but then the Conquest DICOM-node have to be set up and maintained in addition to the PACS node. To us it is easier to go via PACS which always will be set up on all modalities. Now both our centers have switched to Sectra PACS and autoforwarding is based on worklist and we have defined an exam code for constancy tests and one patient defined in RIS to schedule all these test. The worklist also autoforward based on protocol description and a few predefined trigger-words. Another solution might be to set up for query-retrieve PACS.

### Setup on Conquest server
When using the autorouting from PACS to Conquest server: The dicom.ini file was adjusted to forward images having the specified trigger patient name or referring physician name. The dicom.ini was setup to create folders named equal to the Patient ID. Where we do not use the RIS patient, we try to let the ID describe the equipment (e.g. 'CT lab1','X lab5'). Here are the extra importconverters we defined:

`# If patientname starts with Konstanstest, make directory with name=PatientID and save images to this folder, then destroy the input`

`ImportConverter0  = ifequal "%V0010,0010[0,11]","KONSTANSTEST"; {mkdir C:\conquestdicomserver\data\Konstanskontroller\%i\; save to C:\conquestdicomserver\data\Konstanskontroller\%i\%o.dcm;destroy;}`

`# If referring physician (DICOM tag 00008,0090) is Konstanstest.... like above\`

`ImportConverter1  = ifequal "%V0008,0090","Konstanstest"; {mkdir C:\conquestdicomserver\data\Konstanskontroller\%i\; save to C:\conquestdicomserver\data\Konstanskontroller\%i\%o.dcm; destroy;}`

`# Extra because these filters are case sensitive and there are two options for the name format coming from the modalities`

`ImportConverter1a  = ifequal "%V0008,0090","KONSTANSTEST"; {mkdir C:\conquestdicomserver\data\Konstanskontroller\%i\; save to C:\conquestdicomserver\data\Konstanskontroller\%i\%o.dcm; destroy;}`

## Automation templates in ImageQC
Similar equipment with the same type and number of images could use the same QuickTest template and parameter set. Then an automation template is specified for each equipment.

### Result files
For each equipment one could specify a target-text file for the output or just paste from clipboard to Excel-file. In Excel one could create templates with extra calculations and plots to watch the trends as time goes. These Excel-templates could be reused for similar equipment. In Stavanger we have moved on to use Power BI for displaying the results.

### Walk-through on how to setup automation template from scratch
* Acquire the images supposed to be in the image set for the lab.
* Open the images in ImageQC. If the order of the images might differ you might have to find a unique sorting for the images. Use the sort-button(A-Z) and build a robust sort template based on DICOM tags.
* Decide which tests should be performed: Turn on the MultiMark option and select the test tabs and then mark the images (right click in file list) to be analysed with the selected test tab. When satisfied with your selection - save the selection as an QuickTest template.
* Optionally create a new QuickTest Output template or reuse the default or existing template. 
* Decide which parameters to be used (or reuse an existing parameter set that fits the purpose). Export options transpose table and include headers will be ignored (output will always be in one row for each acquisition date and with headers only if file is empty).
* Save the settings/parameters as a new parameter set (connect to the QuickTest Output template before saving).
* Go to Settings -> automation templates: Create an empty automation template by adding (+) and naming the template.
* Define station name (select DICOM file to extract it) and folder path (where the images is sorted into from the image pool).
* Define the sorting of the images if needed. Select parameter set (including QuickTest Output template) and QuickTest template.
* Wait defining the txt-file for the output and turning on archiving until the template is tested and verified.
* Import the images to the folder manually or using the import button.
* Run the automation template and turn on the include headers temporary. Copy (button right to the QuickTest button) and paste to a txt file or Excel to evaluate the output format. Optionally customize an output template and connect to the parameter set.
* Finally go to the automation template in Settings and define output txt file and archiving for the automation template.


