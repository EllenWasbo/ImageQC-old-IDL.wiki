Rename DICOM was originally a standalone application, but is now included in ImageQC for your convencience. DICOM files often come with a cryptic filename not reflecting the content of the file. To work with the files efficiantly RenameDICOM can help by automatically rename the files based on the DICOM header information. Save templates to reuse the name format. The available DICOM tags to be used can be set in the Settings window.

Rename DICOM is opened from the File menu. If there are open files in ImageQC already these will be the default selection in RenameDICOM. Else it works as a standalone.

Rename DICOM can also help sorting files out of folders (put all dicom files of subfolder into the top folder) or sorting files into folders (one folder for each series). Find the specific buttons for this centrally in the window.

## Setting up a name format
If you want to rename a selection of folders and the files within, select the parent-folder of these (Browse...).
If you want to rename files in one folder, select this folder (Browse...).

DICOM elements are added to the selected (folder or file) name format by double-clicking the elements in the list. To change the order of the elements you will need to remove elements from the end and double-click the elements in the desired order.

To test the name format with a few files (the process might take a while with many files), press 'Test 10 first'. 

If the template returns the same name for more than one subfolder or file _NNN will be added to the name (NNN represents a number). 

Sometimes Xs will appear if the format don't fit e.g. number 22222 and format code i03 (3 digits) gives XXX. Try changing the format code (see [below](https://github.com/EllenWasbo/ImageQC/wiki/RenameDICOM#how-to-set-the-format-code-for-an-element) or in test formats in the Settings window (Rename DICOM template tab).

## Renaming files and folders

If you are not sure which name format that will work for you, the 'Test 10 first' button might be useful to get a quick test on the current name format.

To activate the Rename-button you first need to generate the names using the 'Generate names' button. This gives you the possibility to verify the name format before the files are actually renamed.

If the selected folder contain subfolders with DICOM files the program is in folder-mode. The user will work on and verify the folder name format and will not be able to verify the file name format. When renaming the folders a pop-up will be asking whether you want to rename the files within the folders too. 

If the selected folder contain files only (or subfolders without DICOM files) the program is in file-mode and the user will work on the file name format.

## How to set the format code for an element

Select the element in the list and edit the format text-string and Apply. Then generate or test the names again.

The IDL format codes is used. For details you will be referred to the [IDL manual](https://www.harrisgeospatial.com/docs/format_codes_fortran.html#files_2839720996_2868761).

Some of the default format codes will be explained here to give examples of how to change them:

`i04`
'i' means integer
'0' means zero padding
'4' means 4 digits
Ex: 2 becomes 0002, 2222 becomes 2222, 22222 becomese XXXX (too many digits)

`a0`
'a' means text as is
Adding a number means taking the first characters of the string. a0 = all characters
Ex: format a4 of string 'bananas' becomes 'bana'

`f0.1`
'f' means floating number
'0' means as many integer-digits as needed
'.1' means one decimal
Ex: 222.222 becomes 222.2, 2 becomes 2.0

`f2.1`
'2' means 2 digits before comma
Ex: 2 becomes 02.0, 22.222 becomes 22.2, 222.22 becomes XX

`f2.1, "kVp"`
Quoted text separated by comma before or after the number format may help to remember which number was what. Avoid characters that will not work in filenames.
Ex: 2 becomes 02.0kVp

## Save templates
It is possible to save a name format as a template for a specific purpose. The template will save the named elements from the list and the format codes. If the DICOM tag-list is changed and saved to config file (Settings) this may corrupt other templates.

At least one template is required so to delete the default template you need to create a new first and then delete the default.