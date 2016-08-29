# Summary of xray tests

* [Signal transfer properties (STP)](https://github.com/EllenWasbo/ImageQC/wiki/Xray-tests#stp)
* [Homogeneity](https://github.com/EllenWasbo/ImageQC/wiki/Xray-tests#homogeneity)
* [Noise](https://github.com/EllenWasbo/ImageQC/wiki/Xray-tests#noise)
* [MTF](https://github.com/EllenWasbo/ImageQC/wiki/Xray-tests#mtf)
* [NPS](https://github.com/EllenWasbo/ImageQC/wiki/Xray-tests#nps)
* [ROI](https://github.com/EllenWasbo/ImageQC/wiki/Xray-tests#roi)

## STP
Finds mean value of circular ROI. This can be used to plot as function of dose to calculate STP. As I've never had non-linear data to work on this is, for now, just a test to verify the linear STP.

## Homogeneity
Circular ROIs are placed in center of image and in center of each quadrant where mean and standard deviation is calculated.

## Noise
A rectangle covering 90 % of the image is used as the ROI to calculated mean and standard deviation. The standard deviations is a measure of the noise in the image.

## MTF

## NPS

## ROI
Define a ROI as desired using the IDL ROI tool. Probably not working very well for X-ray images as they tent to be larger than the screen. Try using the ROI option in the iImage tool (the first button on the toolbar below the sentering of image section). 