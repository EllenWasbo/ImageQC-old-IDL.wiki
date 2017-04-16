## Version history
* 1.0:   actually many subversions
* 1.001: Published 12.12.2016 (Version logging starts)
* [1.002: Published 03.01.2017](https://github.com/EllenWasbo/ImageQC/wiki/Versions#fixes-version-1002)
* [1.1: Published 17.04.2017](https://github.com/EllenWasbo/ImageQC/wiki/Versions#fixes-version-11)

## Fixes Version 1.001:
* CT number linearity - X/YSTYLE 2 instead of 1 to better visualize all datapoints
* Error on missing (empty) STP when calculating NPS
* Masking zero frequency on NPS image display to better visualize the rest of the image.
* Added label with number of loaded files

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


## Fixes Version 1.1:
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

