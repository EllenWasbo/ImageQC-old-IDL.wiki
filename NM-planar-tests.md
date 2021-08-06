# Summary of NM tests

With QuickTest option:
* [Uniformity](https://github.com/EllenWasbo/ImageQC/wiki/NM-planar-tests#uniformity)
* [Structured Noise Index (SNI)](https://github.com/EllenWasbo/ImageQC/wiki/NM-planar-tests#sni)
* [Header info](https://github.com/EllenWasbo/ImageQC/wiki/NM-planar-tests#header-info)
* [Bar phantom](https://github.com/EllenWasbo/ImageQC/wiki/NM-planar-tests#bar-phantom)

Without QuickTest option:
* [Energy spectrum](https://github.com/EllenWasbo/ImageQC/wiki/NM-planar-tests#energy-spectrum)
* [Scan speed](https://github.com/EllenWasbo/ImageQC/wiki/NM-planar-tests#scan-speed)
* [MTF](https://github.com/EllenWasbo/ImageQC/wiki/NM-planar-tests#mtf)
* [Geometric Mean](https://github.com/EllenWasbo/ImageQC/wiki/NM-planar-tests#geometric-mean)

## Uniformity
Calculate uniformity according to NEMA NU-1 2007.

For Siemens equipment you might have point source images at short distance. ImageQC allow for a curvature correction before calculating the uniformity. 
The correction will be performed by first fitting the image center (optional) to the maximum position using a polynomial fit to the sum of rows and sum of columns. Next all pixelvalues are sorted by distance to the center position and fit to eq. A6 of [Kappadath et al, Med Phys. 2009 Jun; 36(6): 1947–1955.](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3966082/#x0) The first bracket of the equation is regarded as a fitted constant ignoring the actual value of attenuation and thickness of the detector. The output from the fitting process (center position and distance from source to image plane) can be found in the supplement table tab. These parameters can also be marked for output when using the QuickTest option making it available as a tracking parameter when doing constancy controls using Automation templates. The outer lower values are added with the fitted difference from the centervalue. Use the plot options "Curvature fit" or "Curvature correction check" to verify the fit. "Curvature fit" will display the sorted pixelvalues by distance to the center together with the fitted curve. "Curvature correction check" display the original and the curvature corrected x and y profiles (sum of the 10% central rows and columns). 

## SNI
Structured Noise Index (SNI) is a measure of structured noise calculated from NPS. The test is based on the works by [_Nelson et al., J Nucl Med 2014; 55:169-174_](https://www.ncbi.nlm.nih.gov/pubmed/24212975)

SNI is calculated for two large quadratic and six smaller quadratic ROIs defined in the paper by Nelson et al. The numbering of the ROIs are shown below.

<img src="https://user-images.githubusercontent.com/16964680/38246015-a198ada2-3740-11e8-9d70-d82775d46ad8.png" width="256">

The maximum value of all SNI values is calculated as the SNI value for the image. A 256x256 matrix with 4 MCts were used with a flatfield-source. For uniform images the SNI values in the paper was about 0.12 which are very similar to our own results. The authors suggest a threshold of 0.5 for the SNI value.

See also [this link about the SNI metric.](https://www.aapm.org/MedPhys30/articles/QCNuclearImaging.asp)

For Siemens equipment you might have point source images at short distance. ImageQC allow for a curvature correction before calculating using the same algorithm as described above for Uniformity. The plots to verify the curvature correction will only be available for the uniformity test. The estimated quantum noise is taken from the uncorrected mean value for each ROI as the variance is expected to be equal to the counts. Inputs on wether there is better ways to subtract the quantum noise for these cases are welcome.

## Header info
Made for automation of constancy-testing logging sensitivity of the detectors based on expected frame duration of a sheet source covering the entire detector. Retrieve DICOM header information
* frame duration from the DICOM header
* total counts from the total of pixelvalues in the image

## Bar phantom
Calculating FWHM from the bar phantom. Based on Hander et al. Med Phys 24(2) 1997; 327-334

## Energy spectrum
Probably for Siemens e-cam/symbia only: Load text file (.txt) with energy curve to calculate the energy resolution.

The energy resolution is calculated based on an interpolated curve or a gaussian fit to the measurements. Typically the interpolated curve have a higher maximum than the gaussian fit. This will affect the half-max value and thus the FWHM value and finally the energy resolution.

## Scan speed
Plot a vertical profile for a whole body scan with source attached to the detector. The profile can be avareged over a given width and median filtered to remove noise.

## MTF
MTF can be calulated from
* Point-source
* Line-source
* Edge (similar to what we do for Xray-detectors)
* [Circular edge](https://github.com/EllenWasbo/ImageQC/wiki/MTF-from-circular-edge-on-CT-images) - have used this experimentally for the petri-dish we use for the sensitivity test.

## Geometric mean
With this test you can view or save the geometric mean of AP + PA images. NB - this is only tested with images from our Siemens Intevo system with our protocol. Please verify. 