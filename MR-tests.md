# Summary of MR tests

With QuickTest option:
* [Header info](https://github.com/EllenWasbo/ImageQC/wiki/MR-tests#header-info)
* [SNR - Signal Noise Ratio](https://github.com/EllenWasbo/ImageQC/wiki/MR-tests#snr)
* [PUI - Percent Uniformity I](https://github.com/EllenWasbo/ImageQC/wiki/MR-tests#pui)
* [Ghosting Ratio](https://github.com/EllenWasbo/ImageQC/wiki/MR-tests#ghosting-ratio)
* [Geometric Distortion](https://github.com/EllenWasbo/ImageQC/wiki/MR-tests#geometric-distortion)
* [Slice thickness](https://github.com/EllenWasbo/ImageQC/wiki/MR-tests#slice-thickness)
* [ROI](https://github.com/EllenWasbo/ImageQC/wiki/MR-tests#roi)

## Header info
Extract information from the DICOM header. Currently these tags are listed: Imaging frequency, and name of recieve and transmit coil. You can add more DICOM tags to this list using [QuickTest output templates](https://github.com/EllenWasbo/ImageQC/wiki/QuickTestOutput-template). These will not be visible in the table on screen, but will be output to clipboard or file during running [QuickTest](https://github.com/EllenWasbo/ImageQC/wiki/QuickTest).

## SNR
Based on NEMA MS-1 2008

SNR = S mean * sqrt(2) / stdev difference image

Difference image is calculated from two consecutive images (image2-image1, image4-image3 ...) If some images are marked, only marked images will be counted.

Center and size of phantom will be found from maximum x and y profiles to generate the ROI.

## PUI
Based on NEMA MS-3 2008

Center and size of phantom will be found from maximum x and y profiles to generate the ROI.
<img src="https://user-images.githubusercontent.com/16964680/132752766-feb3c201-348b-46ab-97e6-227e4a6520c8.png" width="200">

## Ghosting ratio
Ghosting Ratio = abs[ (left + right) - (top+bottom) ] / (2 * center)
Center of phantom will be found from maximum x and y profiles if marked for optimizing (else center of image).
<img src="https://user-images.githubusercontent.com/16964680/132752910-012b1f76-1de0-470c-b81b-375a6909df78.png" width="200">

## Geometric distortion
FWHM of profiles at 0, 45, 90 and 135 degrees is found and compared to actual input size.
Center of phantom will be found from maximum x and y profiles.
<img src="https://user-images.githubusercontent.com/16964680/132753230-29f16540-7235-4bb8-adb1-7fcb2d8cad9b.png" width="200">

## Slice thickness
Based on NEMA MS-5 2018
<img src="https://user-images.githubusercontent.com/16964680/132753689-9fcedeb8-0562-4dd4-8853-7ef2ddd32b0b.png" width="200">
Slice thickness = tan (wedge angle) * FWHM
For the ACR phantom this is 1/10 * harmonic mean of FWHM upper and lower = 0.2 * (upper*lower)/(upper+lower)
Center of phantom will be found from maximum x and y profiles if marked for optimizing.
Profiles to calculate FWHM can be reviewed. Maximum set from max of median of profile. Background found from mean of 5 outer pixels.

<img src="https://user-images.githubusercontent.com/16964680/132754251-70d79987-d4fb-4d70-8d3a-698fc972bc07.png" width="400">

## ROI
Define a rectangular or circular ROI optionally with a rotation and optionally with an extra offset.