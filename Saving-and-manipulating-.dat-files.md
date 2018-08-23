The structure with the selected header info can be saved together with the image matrix into a IDL-structure using a .dat-file. This is benefitial in the following situations:
* When there is a need to [manipulate header info](https://github.com/EllenWasbo/ImageQC/wiki/Manipulating-header-info) and save this change for later reference or use.
* When the user want to manipulate the matrix or perform analysis using IDL with functionalities not available in ImageQC.
* When the user have reasons to save single images from a multiframe DICOM file.

The structure is saved using the following command:
`SAVE, imageQCmatrix, FILENAME='<filename>.dat'`

To restore this structure using IDL you can use this command:
`RESTORE, '<filename>.dat'`

This function will show the content of the structure:
`HELP, imageQCmatrix, /STRUCTURE`

