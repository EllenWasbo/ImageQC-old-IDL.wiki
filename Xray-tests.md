# Summary of xray tests

With QuickTest option:
* [Signal transfer properties (STP)](https://github.com/EllenWasbo/ImageQC/wiki/Xray-tests#stp)
* [Homogeneity](https://github.com/EllenWasbo/ImageQC/wiki/Xray-tests#homogeneity)
* [Noise](https://github.com/EllenWasbo/ImageQC/wiki/Xray-tests#noise)
* [EI](https://github.com/EllenWasbo/ImageQC/wiki/Xray-tests#noise)
* [MTF](https://github.com/EllenWasbo/ImageQC/wiki/Xray-tests#mtf)

Without QuickTest option:
* [NPS](https://github.com/EllenWasbo/ImageQC/wiki/Xray-tests#nps)
* [Variance image](https://github.com/EllenWasbo/ImageQC/wiki/Xray-tests#variance-image)
* [ROI](https://github.com/EllenWasbo/ImageQC/wiki/Xray-tests#roi)

## STP
Finds mean value of circular ROI. This can be used to plot as function of dose to calculate STP. As I've never had non-linear data to work on this is, for now, just a test to verify the linear STP.

## Homogeneity
Circular ROIs are placed in center of image and in center of each quadrant where mean and standard deviation is calculated.

![xhomog](https://cloud.githubusercontent.com/assets/16964680/21641493/78a48792-d27c-11e6-8f04-b6d6bb06a1f4.png)

## Noise
A rectangle covering 90 % of the image is used as the ROI to calculated mean and standard deviation. The standard deviations is a measure of the noise in the image.

![xnoise](https://cloud.githubusercontent.com/assets/16964680/21641498/7cbb0676-d27c-11e6-886c-f5ba74360679.png)

## EI
Nothing is calculated from the pixel-values in the images for this test. The test is to get easy access to the EI values and the mAs values from the DICOM header to see wether there is a linear relationship according to the IEC standard. 

## MTF
MTF is calculated from slanted edge. To minimize effect of noise the LSF can be fitted to a gaussian or exponential. The discrete MTF is still visualized to evaluate how well the fitting works. Also the tails of the LSF can be cut to reduce noise outside the edge in addition to set a narrow ROI width (slanted edge may restrict the narrowing of the ROI).

Using smoothed curves for the sorted pixel values (edge spread function ESF) and extracting from this the smoothed line spread function (LSF) will degrade the true LSF. But the smoothing is performed with at known filter and can thus be corrected for in the final modulation transfer function (MTF).

![xmtf](https://cloud.githubusercontent.com/assets/16964680/21641502/81d7ede0-d27c-11e6-8f4c-9513fffb8f56.png)

## NPS
Calculate noise power spectrum and optionally variance image.

![xnps](https://cloud.githubusercontent.com/assets/16964680/21641500/7f72892a-d27c-11e6-8ba7-2cd1b9882058.png)

## Variance image
This test is briefly described in IPEM Report 32 Part VII. An image of the local variance of a defined ROI size is calculated and can be used to detect artifacts in the image. In my experience it is not very effectively doing that. 

## ROI
Define a ROI as desired using the IDL ROI tool. Probably not working very well for X-ray images as they tend to be larger than the screen. Try using the ROI option in the iImage tool (the first button on the toolbar below the sentering of image section). 