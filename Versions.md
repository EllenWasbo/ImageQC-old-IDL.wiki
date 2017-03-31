## Version history
* 1.0:   actually many subversions
* 1.001: Published 12.12.2016 (Version logging starts)
* [1.002: Published 03.01.2017](https://github.com/EllenWasbo/ImageQC/wiki/Versions#fixes-version-1002)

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
