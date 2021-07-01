![Open button](https://github.com/EllenWasbo/ImageQC/blob/master/images/open.bmp) The standard option to select file(s) from one folder. Might be problematic with hundreds of files due to Windows limitation. Try the open multiple folder option (advanced selection) to avoid this.

![Open from multiple folders](https://github.com/EllenWasbo/ImageQC/blob/master/images/openM.bmp) Advanced selection of files from a folder that might have multiple subfolders containing DICOM images. Read more about this option [here](https://github.com/EllenWasbo/ImageQC/wiki/Open-images-with-the-advanced-option).

![Open with automation](https://user-images.githubusercontent.com/16964680/39289441-7278996c-492c-11e8-9475-a19030d692c1.png) Open files using automation-templates for effectively analysing images on a routine basis (constancy controls). Read more about this [here](https://github.com/EllenWasbo/ImageQC/wiki/Automation).

DICOM images can also be saved as .dat files, manipulated and opened in ImageQC. Read more about this [here](https://github.com/EllenWasbo/ImageQC/wiki/Saving-and-manipulating-.dat-files).

***

Some DICOM images seem corrupt to IDL, but will open in ImageJ. Examples: Carestream harvested unprocessed images, Siemens gamma camera curvature corrected images. To be able to view and analyse these images in ImageQC you can export image and header from ImageJ by the following steps:
- Open the DICOM image in ImageJ and File-Save as - Text image - make sure the result file is .txt 
- Select 'Show Info' from the Image-menu (Ctrl+I) to view the header and File Save as - make sure the result file is .txt

Now you have two txt files, one with the image and one with the header.
- From ImageQC File-menu select 'Read image (and header) from text file'
- Select the txt file with the image, then select the txt file with the header and third name the .dat file in which the image and header combination will be saved for using this further in ImageQC. Next time you will open this image just open the .dat file like any DICOM file. 

NB - for multiframe images like for the curvature corrected images from Siemens dual head gamma camera, each frame need to be saved separately, but the dicom header txt file can be reused for both.

NB 2 - for the curvature corrected images from Siemens the original pixel size of 0.6 mm is kept even though the matrix is resized. Edit the pixel size to analyse f.x. the uniformity correctly. See [here](https://github.com/EllenWasbo/ImageQC/wiki/Manipulating-header-info) how to manipulate the pixel size info.