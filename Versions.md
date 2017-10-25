## Version history
* 1.0:   actually many subversions
* [1.001: Published 12.12.2016](https://github.com/EllenWasbo/ImageQC/wiki/Versions#fixes-version-1001)(Version logging starts)
* [1.002: Published 03.01.2017](https://github.com/EllenWasbo/ImageQC/wiki/Versions#fixes-version-1002)
* [1.1: Published 17.04.2017](https://github.com/EllenWasbo/ImageQC/wiki/Versions#fixes-version-11)
* [1.101: Published 22.05.2017](https://github.com/EllenWasbo/ImageQC/wiki/Versions#fixes-version-1101)
* [1.102: Published 15.06.2017](https://github.com/EllenWasbo/ImageQC/wiki/Versions#fixes-version-1102)
* [1.103: Published 04.08.2017](https://github.com/EllenWasbo/ImageQC/wiki/Versions#fixes-version-1103)
* [1.200: Published 25.10.2017](https://github.com/EllenWasbo/ImageQC/wiki/Versions#fixes-version-1200)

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

