# Summary of NM tests

With QuickTest option:
* [Uniformity](https://github.com/EllenWasbo/ImageQC/wiki/NM-tests#uniformity)
* [Structured Noise Index (SNI)](https://github.com/EllenWasbo/ImageQC/wiki/NM-tests#sni)

Without QuickTest option:
* [Energy spectrum](https://github.com/EllenWasbo/ImageQC/wiki/NM-tests#energy-spectrum)
* [Scan speed](https://github.com/EllenWasbo/ImageQC/wiki/NM-tests#scan-speed)
* [MTF](https://github.com/EllenWasbo/ImageQC/wiki/NM-tests#mtf)

* [MTF](https://github.com/EllenWasbo/ImageQC/wiki/NM-tests#mtf)
* [Contrast](https://github.com/EllenWasbo/ImageQC/wiki/NM-tests#contrast)
* [Radial profile](https://github.com/EllenWasbo/ImageQC/wiki/NM-tests#radial-profile)

## Uniformity
Calculate uniformity according to NEMA NU-1 2007.

## SNI
Structured Noise Index (SNI) is a measure of structured noise calculated from NPS. The test is based on the works by [_Nelson et al., J Nucl Med 2014; 55:169-174_](https://www.ncbi.nlm.nih.gov/pubmed/24212975)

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

## Contrast
Use the image where the spheres of the Jaszczak phantom are clearest visible. Correct the rotation (da) to get the axis y-axis over the largest sphere. The background is caluclated and minimum value is found for all spheres to calculate the contrast (= (background - minimum value) / background).

## Radial profile
To quantify ring artefacts all pixels in the image is sorted on distance to center of image. Then a radial profile is plotted with an optional median filter. The contrast of the rings can be used to quantify the artifacts. This should be done slice by slice as the artifacts may differ from slice to slice.