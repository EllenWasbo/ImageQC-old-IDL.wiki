Opening images means really to read the DICOM header and make a structure of all selected files and their important head-information. The image data will only be read into memory for the highlighted file (or during calculations) to minimize the use of internal memory. So if you move a file or change the name of it during the session, the program will not work properly.

To open images, you can use either of the two open-buttons.

![Open button](https://github.com/EllenWasbo/ImageQC/blob/master/images/open.bmp) gives you the standard option to select file(s) from one folder.

![Open from multiple folders](https://github.com/EllenWasbo/ImageQC/blob/master/images/openM.bmp) gives you the option to select a folder with multiple subfolders that contain DICOM images. After selecting the main-folder you get a new window where you can select the subfolders from which you want to open all DICOM images.