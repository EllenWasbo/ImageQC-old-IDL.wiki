## Current version
Current version [2.05: Published 26.04.2022](https://github.com/EllenWasbo/ImageQC/wiki/Versions#version-205). Download [link](https://dl.orangedox.com/s79n5zwGiFfe05j2W1) for zip with executable file.

Get notified when a new version is available. Send me an e-mail ellen.wasbo(-the-curly-a-)sus.no and I'll put you on the notify-list.

## Version history
* [2.05: Published 26.04.2022](https://github.com/EllenWasbo/ImageQC/wiki/Versions#version-205) - bugfixes
* [2.04: Published 28.01.2022](https://github.com/EllenWasbo/ImageQC/wiki/Versions#version-204)
* [2.01: Published 15.10.2021](https://github.com/EllenWasbo/ImageQC/wiki/Versions#version-201) - bugfixes and customizable DICOM info export
* [2.0: Published 09.09.2021](https://github.com/EllenWasbo/ImageQC/wiki/Versions#version-20) - added MR tests, reading vendor QC reports, zoom
* [1.89.5: Published 10.08.2021](https://github.com/EllenWasbo/ImageQC/wiki/Versions#version-1895)
* [1.89.1: Published 22.04.2021](https://github.com/EllenWasbo/ImageQC/wiki/Versions#version-1891) - updates on visualization NM planar SNI and Uniformity
* [1.89: Published 09.04.2021](https://github.com/EllenWasbo/ImageQC/wiki/Versions#version-189)
* [1.85: Published 08.02.2021](https://github.com/EllenWasbo/ImageQC/wiki/Versions#version-185)
* [1.81: Published 01.09.2020](https://github.com/EllenWasbo/ImageQC/wiki/Versions#version-181) - Included RenameDICOM. Bugfixes.
* [1.74: Published 21.04.2020](https://github.com/EllenWasbo/ImageQC/wiki/Versions#fixes-version-174) - Updates on Automation templates, sorting options and bugfixes.
* [1.71: Published 31.01.2020](https://github.com/EllenWasbo/ImageQC/wiki/Versions#fixes-version-171) - Bugfixes related to MR as new modality option
* [1.7: Published 10.12.2019](https://github.com/EllenWasbo/ImageQC/wiki/Versions#fixes-version-17) - Rebuild on user settings
* [1.61: Published 30.07.2019](https://github.com/EllenWasbo/ImageQC/wiki/Versions#fixes-version-161) - Quick fix of some errors of v1.60
* [1.60: Published 28.06.2019](https://github.com/EllenWasbo/ImageQC/wiki/Versions#fixes-version-160) Advanced open files option, automatic MTF/NPS task based analysis, more automation
* [1.50: Published 11.12.2018](https://github.com/EllenWasbo/ImageQC/wiki/Versions#fixes-version-150) Customizable QuickTest output introduced
* [1.43: Published 14.08.2018](https://github.com/EllenWasbo/ImageQC/wiki/Versions#fixes-version-143)
* [1.42: Published 14.08.2018](https://github.com/EllenWasbo/ImageQC/wiki/Versions#fixes-version-142)
* [1.41: Published 14.05.2018](https://github.com/EllenWasbo/ImageQC/wiki/Versions#fixes-version-141)
* [1.40: Published 27.04.2018](https://github.com/EllenWasbo/ImageQC/wiki/Versions#fixes-version-140) Automation introduced
* [1.300: Published 03.04.2018](https://github.com/EllenWasbo/ImageQC/wiki/Versions#fixes-version-1300) Config rebuild (Sorry - a few quite irritating bugs. Version 1.40 coming up in a few days.)
* [1.200: Published 25.10.2017](https://github.com/EllenWasbo/ImageQC/wiki/Versions#fixes-version-1200) QuickTest introduced
* [1.103: Published 04.08.2017](https://github.com/EllenWasbo/ImageQC/wiki/Versions#fixes-version-1103)
* [1.102: Published 15.06.2017](https://github.com/EllenWasbo/ImageQC/wiki/Versions#fixes-version-1102)
* [1.101: Published 22.05.2017](https://github.com/EllenWasbo/ImageQC/wiki/Versions#fixes-version-1101)
* [1.1: Published 17.04.2017](https://github.com/EllenWasbo/ImageQC/wiki/Versions#fixes-version-11) GUI rebuild
* [1.002: Published 03.01.2017](https://github.com/EllenWasbo/ImageQC/wiki/Versions#fixes-version-1002)
* [1.001: Published 12.12.2016](https://github.com/EllenWasbo/ImageQC/wiki/Versions#fixes-version-1001)(Version logging starts)
* 1.0:   actually many subversions

## Version 2.05

### Bugfixes
* Now accepting PET QC Daily (PDF) with Failed results
* Lower right icon in Settings-Automation now correctly showing document
* Save import path in Open Auto dialog now working
* Importing with automation
    * fixed bug when calculating days since acquired - had some issues when switching month and year
    * path separator now present when files not regarded as image.
    * Protocols containing signs (eg. ':') now handeled (converted to '_') without errors.


## Version 2.04

### File search
For some users the IDL SPAWN command to run cmd commands do not work correctly. Changed all SPAWN, 'dir… commands to FILE_SEARCH. This might also prevent some issues with special characters.

### File > Read image and header from txt
This function to accept multiple inputs (select all image-txt files, then all header-txt files). The files will automatically be saved with the same name as the original image name, but as dat. (This functionality is for DICOM files not recognized by IDL, but by ImageJ. This option is to be able to open these in IDL.)

### Zoom
Zoom reset if new files opened (unless Append i checked)

### Automation templates
* Added option to ignore station name and use the additional DICOM criteria only. Keep station name in template blank to achieve this. Useful if f.x. PACS changes the station name on export as we experience. Now we use DICOM tag 0018,1000 (Device serial number) for some equipment as a problem solver.
* Changed summary when importing data - template name shown with number of files imported (used to be station name)
* Restructured config file - hopefully all old config files from previous versions will be accepted. Pop me an email with your config file if not and I will fix it.
* If running automation with 'pick files' that are already in Archive will not generate a new Archive if by accident accepting save to Archive. Question on archiving do no longer pop up if Archive is a part of the file path.
* When importing/sorting images for automation the user can now ignore files older than a specified number of days (and save this to config). We have an issue that our PACS sometimes autosend old images repeatedly. 
* Analysing images that match filenames already in Archive will be ignored. This is stated in the log. This is to prevent reanalysing the same images and logging this with duplicates.

### Bugfixes
* QuickTest - results in clipboard message from v2.01 now only is displayed if user select 'Yes' on option to copy to clipboard.
Current results now reset if ROI type in ROI test changes.
* Fixed some issues with exposure modulation type and spot size missing as selectable parameter in lists 

### Settings
Added option to view DICOM header of any file from RenameDICOM settings

### RenameDICOM
Sort into folders of same series UID - now added series description to this as some vendors use the same series UID for multiple reconstructions.

### CT
* MTF calculation from wire adjusted to be more robust on ROI size and noisy input data. (Normalization on total dataset, not pr slice and better background subtraction). Sorry if you use this test for constancy. You might consider rerun analysis of old images to get consistent results.
* Added ring artifact test to start exploring how this could be done. Inputs appreciated
* Added option to save rotated positions for ROIs of the CT homogeneity test. NB - headers still display 12,15,18,21 oClock referring to 12 oClock for the non-rotated positioning.

### Xray
Homogeneity test can now be performed with a specified distance (relative to image size) and with a rotation. Headers changed from upper/lower/left/right to numbered ROIs but with the same order as before (default upperleft,lowerleft,upperright,lowerright).

### MR
* Geometric distortion - now handle asymmetric images and when closing/opening new images the annotations are cleared/refreshed as they should.
* Ghosting - now handle asymmetric images
* For SNR, PIU and ghosting the upper part of the circular ROI can be cut by a user defined amount to avoid the structure in the ACR phantom.


## Version 2.01

### Config file
* Added option to restore from existing config file at startup screen (when new version).
* Added option to locate existing config file from User settings for easier access to redo the locate config file. (Locate config file differ from restore config file. Locate config file point to the path for the config file. Restore config file replace ImageQC\data\config.dat. Locate is useful when there are no writing permission to ImageQC\data or you have multiple installations sharing one config file. NB - those installations need to use the same version.) 
* Added option to view the current config path as information from User settings ('View config path')

### Automation templates
Updated to also read Siemens CT constancy pdf files after upgrade to VB48A to VB20A

### QuickTest
When running QuickTest manually a finished-message will be displayed with option to copy to clipboard

### Exporting DICOM info
Added customizable templates to save selected image information as table (to clipboard or txt file). Same button as before - the copy button in the lower left corner. Default template having zPos and mAs to export mAs profiles when testing AEC for CT. To get all modality specific information (as default previously) select the 'Fill list…' option.

### Fixes to MR tests introduced in v2.0
* Changed MR test PUI to PIU :) Saved parameters for this test might be lost. Optionally send me the backup config file and I will fix it (I could not bother to make a general fix for all future for this short term mis-spelling).
* Ghosting ratio multiplied with 100 to get Percent Signal Ghosting (PSG) according to ACR QC manual
* Geometric distortion relative to true width and absolute value of difference - according to NEMA MS-2 regarded as a better reference than the one used in version 2.0. Also added red circle to visualize a circle of the actual width specified.
* The plottet profiles from slice thickness were by error from the first row in each ROI, not the average profile as used in the calculations. This looked strange when considering the max value compared to the profile. Now fixed so that the plottet profile is the average profile too.

### Bugfixes:
* Lower part of file-list disappearing now fixed
* RenameDICOM:
    * Renaming files on USB-disk now fixed due to the hidden folder often found there
    * Renaming files where no information found for the chosen tags now handled
* openMulti (the double-folder button) handled multiframe DICOM files from version 2.0, but selecting single frames was not working properly. Now this is fixed.
* And more…


## Version 2.0

### Main changes: 
* More options to read vendor test files (pdf,txt,xml) - included as automation templates
* MR tests for ACR phantom (and others)
* Added zoom option

The list of loaded files can now show filenames, as before, or be set to show a string according to the RenameDICOM file template with template name equal to the modalityname. This is a quick option when actually renaming the files is not what you want.
RenameDICOM - Added a few buttons for ease of use + fixed a bug when trying to save empty templates

### Bugfixes
* openMulti (the double-folder button) now also handle multiframe DICOM files
* Setting offset for ROI-test with Xray now respond as intended

### User settings
* Some layout adjustments in Settings - hopefully to better understand how to use it.
* Finished import option to import selected templates from existing config-files (easier to share templates)

### Automation templates
* Added option to read vendor test results from pdf and txt via automation templates. Currently these vendor result files handled: 
    * Siemens CT Constancy and Siemens PET Daily QC (copied code from getSiemensQC to automate this process further)
    * Added option to read PET Daily QC for newer models (VG76/VG80 at least)
    * Option to read PET Daily QC xml files from Siemens PET-MR (QC…xml)
    * Philips MR ACR and PIQT (read transmit gain and central frequency)
    * GE QAP (xray)
* Prompted to create empty resultfile for Automation template if path points to a file that do not exist.
* Progress messages (top row main window) now show more information also when software is very busy (used to get white).

### PET
Changed Uniformity to be the first test and activate QuickTest and automation templates (primarily to include option to read PDF from Siemens Daily QC without using getSiemensQC as a standalone software)

### MR
Removed the temporary position test (nr.2) and replaced with SNR, PUI, Ghosting Ratio, Geometric Distortion, Slice Thickness and userdefined ROI. I'm not myself an MR physicist so please tell if I have done something stupid or not optimal.


## Version 1.89.5
(Added surface.bmp to images so replacing only ImageQC.sav will not be enough unless surface.bmp is added manually).

### General
* Added visualizer - surface plot (new button in toolbar to the lower left of the image display)
* Code for reading DICOM header rewritten to be more robust
* Added instructions in manual for how to read images via ImageJ if IDL do not accept the DICOM (e.g. Carestream harvested unprocessed images, curvature corrected images from Siemens gamma camera). See description here: https://github.com/EllenWasbo/ImageQC/wiki/Open-DICOM-images)
* Layout of settings: bottom buttons moved to left - better on small screen.

### Automation templates
* The function for moving files out of the Archive to rerun the analysis will now have the option to select start date for this process.
* More options to stop/continue/skip to next when looping through multiple templates (default setting to auto-continue can be found in Automation settings)

### NM - barphantom
* Fixed error in test BarPhantom when the order of barwidths differ between the images (used to be locked to the active image).

### NM - Uniformity and SNI 
* Curvature correction for point source images at short distance changed from parameter based to a curvefit. The fitted parameters are listed in the supplement table which is also possible to add to the QuickTest output. Read more about this in the user manual. Also the save corrected image as dat is removed as the options to view and verify the corrected image was improved in v1.89.1
Speeded up SNI calculation by averaging not only by equal distances from center but also close to equal distances from center (1/10th of the defined smoothing width regarded as close enough) 

### PET
* Uniformity - values from center ROI no longer missing in visual plot.

### MR
* Set fixed number of decimals for center frequency to 6 due to a fix in a previous version optimizing number of digits in general that did not work well for this parameter.

## Version 1.89.1

### Bugfix: 
Introduced GE DICOM info about IR/AI strength and with that introduced error for some older GE. Fixed.

### NM - Uniformity and SNI
* Option to view the curvature corrected image in the Image Result tab
* Option to plot the curvature correction to verify the correction (only in the Uniformity tab)
* SNI - more options to change parameters and to visualize steps in the calculation
* SNI - estimated quantum noise now corrected by the mean value of the correction matrix within the ROI. (Saw that this was needed when watching the NPS curves and corresponding estimated quantum noise portion).

## Version 1.89

### General / performance
- Alternative save path if writing permission missing on ImageQC\data = C:\Users\<username>\Documents\ 
- Bugfixes 

### Automation templates
- Removed option include data in subfolders and only analyse last date as newer/better options have replaced the need for these. (Run automation for selected files and move all files out of archive).
- Included visual feedback on output template linked to parameter set.

### CT
- Added tag 0053,1042 to kernel informaiton when GE CT = IR or AI strength
- Image number from GE DICOM is string - converted to number to work with the automated MTF_NPS analysis
- Added Filtertype and spot size to the information-fields (below the image)

### Xray 
- Added option to read GE Xray QAP result files using automation template
- Added more options on table output for the homogeneity test (calculated difference from average)
- Added test ROI with option for extra offset - useful for additional tests with automation template
	- ROI can be circular, rectangular (optionally rotated)
- Added option to change the ROI size for the noise test (default is equal to old preset)
- Added focal spot size to the information-fields (below the image)

### Automated MTF-NPS calculations (from File menu)
- Added info-tab describing the expected input and how it is treated
- Added option to split series selecting z-ranges for MTF and NPS
- Bugfixes

### RenameDICOM 
- Browse folder text field now editable


## Version 1.85
Versions 1.82..1.85
### General / performance
**Extra offset**
Previously extra offset only for MTF and same for CT and Xray - now split so that the same parameter set can have separate values for CT and Xray. Added option to define offset by mm, not only by pix

**Avoid crash on save**
Now checking for writing permissions before executing SAVE and PRINTF (instead of crashing….). Config file can now have any location. The location information will be saved in file on C:\Temp

**Blocking functionality**
To prevent saving to config by several users at the same time blocking is used. The functionality is updated.
* Moved blockingstamp to config structure (not a txt file anymore)
* Username and time of last update to config-file shown in settings (lower left corner)
* Button 'Remove blocking' changed to 'Claim permission to save' same effect as before.
* Also option to autodelete blocking after x hours (default 8 hours).

**Bugfixes including**
Among the bugfixes are:
* RenameDICOM now saving templates properly
* RenameDICOM now handle input as multiframe files already open in ImageQC
* QuickTest - delete templates now work
* Fixed error on sorting images (linked to automation templates not existing with fresh config file)
* MultiMark selection now kept after a visit to the Settings-window (restore option)
* Saving/restoring to config file with lost contact to file-path now with error message
* Accepting DAP as byte(4) - please tell if you see similar issues with byte-error and ImageQC crashing. It's a quick fix, but I would have to know about it and test.
		
### Settings
* Importing selected templates from other config file now possible
* Now possible to add DICOM information to QuickTest output exceeding those predefined in 'Header info' test. Define these in Settings -> QuickTest Output templates (lower right corner)
* Option to test RenameDICOM template output on DICOM file.

### Automation-templates
* Any DICOM information can be added as criterion for importing/sorting DICOM files from the image pool.
* Better information dialog after import/sorting from the image pool.
	
### CT
* Better search for max of MTF CT bead - previously failed with smooth filters
* Added test ROI with option for extra offset - useful for additional tests with automation template. ROI can be circular, rectangular (optionally rotated).

### NM
* Added possibility to view and save geometric mean images (as .dat) from AP/PA images. Per se it is assumed that the frames is in one file with all images from both detectors combined - first half of imagestack = first detector, second half of imagestack is opposite detector. (Works with one file from Siemens - not tested for any other filetypes - please tell if you want to test with another filetype/vendor).


## Version 1.81

**RenameDICOM included in ImageQC**

RenameDICOM was a standalone application, but now included in ImageQC for your convenience. DICOM files often have names that do not reflect the content. Use RenameDICOM to name the files based on the header information. Build templates for automation of renaming for different tasks. Find RenameDICOM in the File menu and as a separat tab in the Settings dialog box.

**Fix of errors introduced in previous version (v1.74)**
* From version 1.74 series UID replaced datetime and seriesNmb to group images of same series during QuickTest. This did not work for all datasets. Now special treatment to GE CT is performed. Might not always work….
* Fixed bugs in the multi-level sorting option fixed. Errors seen especially with use of descending sorting order.
* Fixed bug in Automation dialog on option to put all files from Archive back into top folder to re-run analysis.

**Import of image and dicom-header as txt**

IDL do not accept unprocessed (raw) dicom files from Carestream. ImageJ do. Images exported from ImageJ by Save as -> Text Image. Also header info was saved as text, then imported to ImageQC. Find from the File menu "Read image and header as txt". Header info will be asked for in the process. Image and header information can be saved together as .dat file. Dat files can be opened in ImageQC the same way as dicom files can.

**Miscellaneuos**
* When output-template set up to "pr series" and not all images in that series was included for quicktest this might cause errors (including empty results for those images not marked). Fixed this error.
* Ctrl+A now available to select all images in list
* Table view now better in sync with active image in file list.
* Added MR tags (receive and transmit coil name) + test for object center in image
* Added option to export config file as XML to view content in fx Excel


## Fixes Version 1.74

**QuickTest**

Until now the program would give a warning when number of images in dataset do not match the number of images there when the template was created. Now the program will only warn if there is less images than needed to perform all tests. The QuickTest template is created ignoring images after the last image marked for testing. In automation templates it is also possible to delete the images that exceed the number of images to test. (i.e. minimizing the size of the archive). 

**Automation**
* See comment above on QuickTests - deleting images exceeding the range of tested images now possible.
* Rebuild on user interface for the automation dialog for better functionality and speed.
* Changed button 'Run this' to 'Run selected' and opened up for selecting more than one template.
* Added button 'Pick files' where analysis on selected files can be performed using the selected template. This option can be used when a reanalysis for a specific dataset should be performed.
* Added button to open result-file directly from the dialog.
* Added button to put files in Archive back to parent folder to re-run analysis
* When files are put into archive and there is only one image to archive per date, the file is not put into a subfolder named by the date, but directly under the Archive folder with a prefix equal to the date-string.
* Better report after end of analysis.
* Added option to set default path for import of files for analysis. Editable in settings.
* SR- and Patient Protocol files renamed during import/rename process to better identify these.
* Option to delete empty folders after the import/rename process.
* Settings automation: Adding automation template start with empty template, not a copy or error if path not defined. Duplication is possible as before with the duplicate button. Warning if trying to close/switch without saving.

**Export**

Fixed error when exporting dicom information to clipboard. Elements with more than one text/number now combined with |. Used to be first text/number only, but caused program crash in some specific situations.

**Sorting**

Multi-level sort order by DICOM header element, as previously available in automation templates, now also available in main window for selected (or all) images. Added ascending/descending option for both. Sort pattern can be imported from automation templates or saved to automation templates.

**Other**

* If mAs not given in DICOM header, this is calculated from mA and exposure time if present.
* Images of the same series might have different series time registered. Recognizing images as same series previously sorted by acq.number + series.nmb  + series.time. Now images of one series is identified by series UID.
* DICOM-dump file deleted when program stopped.
* Several small bugfixes.


## Fixes Version 1.71

**Bugfixes**
* Fixed errors related to MR as new modality available
* Output template lists now updates in paramater sets when edited
* Fixed crash when selecting Help -> About ImageQC…
* Fixed crash when importing/renaming for automation - files given same name now avoided

## Fixes Version 1.7
* All user settings (parameter sets, QuickTest, output and automation templates) are now in one dialog window for better overview and to be more user friendly.
* QuickTest and automation templates are separated into the different modality types. First time with new version the user will be asked to sort existing QuickTest  and automation templates into modality types.
* Saving changes to config-file (user settings) prevented when multiple sessions. Blocked by first session.

**General details**
* Automation template - when importing/renaming images Patient ID is added to the filename
 * Stationname_patientID_protocol_seriesNmb_imgNmb
* Window level from DICOM header added as option
* Change of option "Include filename" in QuickTest export now works without recalculating test tests.

**CT**
* MTF: Option to center ROI for circular edge changed from search for max to optimize center of ROI. Seen that this reduce variance of results.

**Xray**
* Variance image test - much faster algorithm and functionalities more similar to other tests
* DAP read from tag 0018,9473 (Acquired Image Area Dose Product) if not found at 0018,115

**MR**
* Added MR modality and one test (imaging frequency found from DICOM header)

**Bug-fixes**
* Writing comma as decimal separtor should be translated to point when pressing enter or if the text field is loosing keyboard focus. Loosing keyboard focus part was missing for quite a few text fields. Now this is fixed.
* ROI now updating when (de)selecting avoid search (CT number) and changing position with last mouseclick in image.
If results present when new files appended - crash now avoided

## Fixes Version 1.61
* Fixed error when trying to open files using the new advanced option.
* Fixed error when copying the Supplement table
* CT homogeneity test: Added stdev values to the supplement table.

## Fixes Version 1.60
Version 1.60
Biggest news:
* added advanced open files option
* automatic MTF/NPS task based analysis (File -> Run MTF/NPS….)
* Added more automation to the automation templates

General
* The previous open files from multiple folders is now more advanced and interactive. Primarily attempted for (but not restricted to) tomographic images.
* Automation:
 * Added option to extract files and move these to the corresponding path based on station-name (station name and path coupled in the automation template) NB - if more than one template correspond to the same stationname (lab), one would still need to do some sorting manually).
 * Number of unanalysed files are visible in the dialog box for automation
 * All templates can be run by one click (still require pushing Yes in between the templates)
* Added template manager for the QuickTest templates (renaming, reordering possible)
* NB! Header from quick-tests now one line (works better with PowerBI). Empty columns removed. As a consequence the output structure will be somewhat changed. Sorry if this is inconvenient.
* formatCode when numbers extremely high/low - added number of decimals of exponetial numbers
* Added maximum of absolute value to the output template for quicktest (typically for largest difference regardless of +/- difference)
* Added option to include/exclude filenames from the export for QuickTest.
* Added option to select images within range of img numbers (DICOM img number). Rightclick loaded images list and this option can be found among other selection-options.
* Double-clicking a file in the filelist will no longer mark that image as this causes trouble when scrolling through images with arrow-keys
* Option to define default path in parametersets is removed. Last used path is set as default path for subsequent file/folder-selections.
	
Bugfixes
* Fixed error with multimark message telling that template need validation. Save template (overwrite) while used with a "good" dataset to avoid further error-messages from old templates.
* Fixed error when deleting automation template if there is only one template
* Better avoiding crashes due to non-image files such as SR and directory files
* Fixed error when adding new QuickTemp output templates if only the simple All columns is set as default output for a test.
* Fixed error when seaching for files in address containing blank spaces
* Fixed error where sometimes images are not updating
	
CT
* Position of ROI for bead or wire with MTF now possible to automate with search of max in full image.
* MTF can be displayed as cy/mm (default) or cy/cm.
* File -> Run MTF/NPS auto-analysis program (circular edge based analysis of MTF from multi materials as defined in the CT Number test, MTF results sorted on kernel, mAs(dose) and material (contrast), NPS results sorted on kernel and mAs)
* Added HU water as test (QuickTest option) - does the same as the Noise test, but less. Added to be able to select different images for the noise test and the HU of water test when using the QuickTest option.
* CT number test added as quicktest option.
* Header info added as quicktest option (listing: kVp, mAs, CTDIvol, software version)
* Noise (avg diff and avg HU) now per series in dataset

Xray
* Changed name of test Exposure to 'Header info' to better include more header info and better describe the test
 * Added SDD and detector ID to the 'Header info' test
 * NB! Default output structure changed due to this so if you are appending old results columns will not match.

NM planar
* Added test MTF/FWHM from barphantom, also as quicktest option

## Fixes Version 1.50
Version 1.50 
(new version-number-jump due to customizable output from QuickTemp + a lot of small fixes)

### Display main window
* Marking/selection options now moved to pop-up menu by right mouse clicking the file-list.
* Window level can be set by right-clicking and drag/release two corners of a rectangle in the image. Window level is then set to min/max in this area.
* When opening files from multiple folders a trick is done to use the normal file-browser-window with its abilities.
* Added "Supplement table" for additional quantitative information from the calculations - this will gradually be filled with contents in later versions

### Image information more modality specific
* Export of image information to clipboard is now adjusted to current selected modality (automatic or manually adjusted by selecting another tab). Not all parameters are interesting for all modalities (fx slicethickness not actual for xray).
* When manipulating the header info (Edit parameters…. Lower left corner) only parameters actual for the current selected modality is visible.

### Automation templates
* Auto-delete  of files that are not accepted in the analysis are now possible. E.g. SR files and files with no acquisition date like Patient Protocol screenshots.
* Automation templates can now also be run from the automation setup dialog.

### QuickTest output-templates
* Which values from the tables to export for the QuickTest option is now customizable and can be saved together with the paremeterset. The template manager is found from the settings menu.

### Bugfixes
* Import more flexible to different datatypes in DICOM i.e. hopefully reduced number of errors when opening files
* Fix when opening old .dat files saved in previous versions of ImageQC.
* Fix when sorting across negativ/positive values in automation templates.
* And more

### Code-structure fixes
* All analyseStrings put into analyseStringsAll to more easily add modalities and remove some tedious code

### CT
* MTF 3d display a warning if the kernel do not match for all images in the selection.
* MTF option - show tabular results from discrete or gaussian MTF
* Fixed error in discrete MTF when calculating from bead where bead is not ~centrally located in ROI and cut LSF is used. (LSFy used to be cut similar to LSFx, this is now corrected).

### Xray
* Now also readout AEC-information, detectorID and filtermaterial
* Rearranged information in lower left window to make room for  AEC, DAP, detectorID, filterMaterial
* Reading uA/uAs instead of mA/mAs (NB -some vendors only express some of these values as integers mA*time(s) might not equal mAs)
* Changed test '4. EI' to '4. Exposure' and adding kVp and DAP to the result-table. This is to extract these parameters for example with the purpose to do constancy-testing of AEC.
* MTF option - show tabular results from discrete or analytical MTF

## Fixes Version 1.43

* Fixed errors when restoring old config-file. Added option to backup config file from menu Settings.
* Fixed error when deleting 1 of 1 automation templates.


## Fixes Version 1.42

### General
* "Check for update" in Help menu with link to the versions page on GitHub.
* Removed filename written on image-display as this was more often annoying than informative
* Moved some GUI elements to more logical places

### Xray
* Removed ROI tab (should be removed in v1.4, but the GUI part was forgotten and caused errors).
* Fixed error when importing images where EI saved as BYTARR[6]. Seen for one old CareStream lab

### NM planar
* Uniformity-test recoded
 * Option to correct for Point-source - imager distance when performed closer than 5 UFOV
  * Corrected using inverse square law and differnt pathlength in detectormaterial according to Kappadath et al, Med Phys 36(6), 2009 pp1947-1955
  * For NaI(Tl) linear attenuation coefficient ~2.2/cm could be used
 * Fixed error when resizing image to 6.4 mm+/- 30% pixels. From version 1.3 this resizeing were incorrectly performed. Now it is a sum of (2xn)x(2xn) pixels down to matrixsize fulfilling the pixelsize 6.4mm+/-30% (i.e. closer to NEMA-NU1-2007) .
* SNI: Same correction for point-source-imager distance as for uniformity possible.
* ROI for Uniformity and SNI found for each image separately (previous versions assumed similar images in stack). Based on nonzero part of image.
* SNI: ROI text labels added to better visualize which area the ROIs corresponds to

### NM SPECT
* Fixed error when opening multiframe planar rawdata for SPECT

### PET
* Added button to retrieve administered activity and time from DICOM header for the crosscalibration test.


## Fixes Version 1.41
* Fixed error when saving first QuickTemp.
* Fixed error with centering profiles. Error was a problem with CT MTF from bead where profile have few points. MTF calculations with circular edge change little (1-2%) and is more correct. For bead measurements and sharp filters (not optimal method anyways) some erroneous results might previously occur that are now corrected. For smooth filters the results change by 1-2 %.

## Fixes Version 1.40
### General
* Automation template for  loading and analysing images. Targeted at frequent constancy controls with the same number of images analysed with the same set of tests each time. Description on how we use this in Stavanger see the Wiki.
* Multiframe images can now be opened together with other files (single- or multiframe).
* Multiframe images is no longer restricted from sorting and frame number is added as sort-option.
* Multiframe images is no longer restricted from QuickTest and the multimark-option.
* Export option to transpose table - primarily targeted on the QuickTest export choosing between row or column export. Column is default. With many measurements row will be better to work with in Excel.
* Moving the application on screen is tracked so that popup-windows follow this replacement.
* Works with smaller screensizes (scrollbars working better).
* Moved some options from the settings menu into the Edit/manage settings dialogbox.
* Different sized images can now be calulated for some tests: homogeneity, STP, noise
* Removed the userdefined ROI test as it is not working properly. Might be included back and optimalized on request.
* Some bugfixes (and probably some new and fresh bugs).

### CT
* The material and position table for the CT Number test (sensitometry test) can now be imported from a set of Catphan versions. Changes can be done and saved together with the parameterset (edit/manage settings).
	
### NM planar
* SNI results can now be displayed in image results as 2dNPS (filtered by human visual response function) for the selected region (in the table). If no region is selected in the table, the filtered 2d NPS for the region with the maximum SNI-value is displayed in image results.
* Added test where total count and frame duration is extracted as table.

## Fixes Version 1.300
### General
* Config-file is restructured and expanded to take more than one parameter set and quick test templates.
* When opening new images the append/replace question is no longer displayed. Instead an append-button can be set and saved as default.
* Export settings is taken from the Settings menu onto the main window for easier access.
* Added option to sort images by filename, acquisition time, series number, image number or z position.
* The mode changes now automatically  according to the modality of the images (DR,CR,CT,NM,PT) when opening images. If append is used, this is ignored. The user may also change mode as before. 
* SPECT is now regarded as a separate modality in ImageQC by finding modality NM together with a slicethickness for the image.
* Set and get center buttons replaced with buttons with icon-images (arrow and spyglass).
* Added color-table inverted grayscale.


### CT
* Slicethickness: Added beaded ramp with two vertical ramps (for use with GE phantom). These are drilled holes and thus added option that ramp density is lower than background.
* QuickTest option for CT now possible. This results in som reordering of test as not all tests are prepared for the QuickTest option.
* MTF: Offset for center of ROI from center of image now possible. This was done to prepare for QuickTest using different center for MTF evaluation than for other tests.
	
### Xray
* MTF: Offset for center of ROI from center of image now possible. This was done to prepare for QuickTest using different center for MTF evaluation than for other tests.

### NM planar
* SNI calculation to test for structured noise according to Nelson et al, J Nucl Med 2014;55:169-174.
* Uniformity-test is replaced by the NEMA calculations for uniformity.
* Added frame duration and termination conditions to parameters read from header. Displayed in text-info for planar NM, not for SPECT.

### SPECT
* Separated from NM. If image has modality NM and have slice thickness the mode changes automatically to SPECT as the image is opened.


## Fixes Version 1.200:
### General
* Working on QuickTest option. Numbered tests available for QuickTest which means that a set of tests can be performed with one click and results can be exported as a set. Per se only available for Xray.
* Added 3d visualization through slicer3 IDL widget application. Not very intuitive to use. Some help can be found [here](http://www.geo.mtu.edu/geoschem/docs/IDL_Manuals/IMAGE%20PROCESSING.pdf) from page 43 further 
* Added movie visualization option. All images (if same size) shown with a user specified frame duration).
* Saving structure of image(s) and header-info possible from the File menu to be able to edit files in IDL.
* Added possibility to edit header-info fx to add missing values like pixel size which is important for most of the tests.
* Acq.Date no longer mandatory in DICOM files.

### Xray
* Added Exposure Index as separate "test" to extract EI values from DICOM header for selected files
* Ready for QuickTest
* MTF calculation more robust on noise and angulation when finding the edge.

### NM
* Fixed bug importing images with more than one energywindow
* Added FWHM/FWTM from final gaussian MTF for line and edge options

## Fixes Version 1.103:
### CT
* Fixed some issues on adding more ROIs to the CT Number test.

### PET
* Fixed error in cross-calibration showing -1 instead of mean of means

## Fixes Version 1.102:
### General
* Bugfixes avoiding program crashes
* Changed collected date info from study date to acquistion date
	
### NM
* Added MTF from edge (ongoing project)

### PET
* Update on Recovery Coefficient test.

## Fixes Version 1.101:
### General
* Bugfixes avoiding program crashes
	
### CT
* Fixed: Updating ROI when switching between ramp or beaded ramp for slicethickness.
	
### Xray
* Variance image removed from NPS test and added as a separate test. Added editable ROI size for variance calculation.

### PET
* Reads out more DICOM tags (injected dose and injection time)
* Added Recovery Coefficient test. Still under construction. Pr se only max value in spheres found.


## Fixes Version 1.1:
Quite a rebuild from previous versions: Not enough to just replace ImageQC.sav. 
To keep default values established in config file. Save a backup of the config file (\data\config.dat) before replacing the program. To restore this config file use File->Restore default values from backup config file.

### General
* Improved layout.
     * Plot using more modern functions. These plots can also be edited.
     * Replaced buttons for marking with dropdown list for actions. Added "Remove all marks"
     * Removed all 'Update ROI' buttons. ROIs updates automatically.
     * Added colortables (typically for use with NM/PET)
     * Improved behaviour with multi-monitor setup.
* Added option to backup config file and to restore from backup file fx from previous versions.
* Double-click in image triggers 'Set center'
* Selecting a file in the file-list and then double-click this file will mark this file only. (Might not work with a slow system especially with graphics updating due to existing results)
* File->Preferences. Define whether copy to clipboard should include column labels for tables and the decimal mark (. or ,).
* Very large and very small numbers better handled.
* Bugfixes avoiding program crashes

### CT	
* Changed homogeneity table once again. Now mean values and difference from center. Plot on difference from center.

### NM
* Load energycurve - accepting a bit more on input file format. Still only Siemens-files tested.
* Demanding quadratic ROI with analyse 3d function for MTF. To avoid bug.
* Fixed annoying errormessages popping up per image instead of at the end of analysis
* Smoothing for line source set to 0 to get usable FWHM/FWTM values. For circular edge smoothing is still needed, but also corrected for in the MTF. FWHM/FWTM for circular edge might not be comparable to line source measurements under similar conditions.

### PET
* Crosscalibration and uniformity-test fixed and verified using real data.

## Fixes Version 1.002:
### General
* Problem with some DICOM tags saved as 8 byte array, converted to float
* Function to get zpos of all marked images getZposMarked(struct, marked)

### CT
* Changed order of CT tests
* Changed CT linearity (CT number) to be more custimizable with userdefined table of materials and positions.
* Changed CT homogeneity table to show mean values for all ROIs, not difference from center for the peripheral ROIs. Added also plot of the mean values.
* MTF table values from gaussian MTF (if available)	

### Xray
* MTF(X ray) ignored possible frames>1 for DICOM images - fixed

### PET
Added PET tests: 
* Crosscalibration
* Uniformity (similar to CT homogeneity, but calculate difference between slices rather than standard deviation for ROIs)

## Fixes Version 1.001:
* CT number linearity - X/YSTYLE 2 instead of 1 to better visualize all datapoints
* Error on missing (empty) STP when calculating NPS
* Masking zero frequency on NPS image display to better visualize the rest of the image.
* Added label with number of loaded files

