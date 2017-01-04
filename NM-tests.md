# Summary of NM tests

* [Energy spectrum](https://github.com/EllenWasbo/ImageQC/wiki/NM-tests#energy-spectrum)
* [Uniformity](https://github.com/EllenWasbo/ImageQC/wiki/NM-tests#uniformity)
* [Scan speed](https://github.com/EllenWasbo/ImageQC/wiki/NM-tests#scan-speed)
* [Contrast](https://github.com/EllenWasbo/ImageQC/wiki/NM-tests#contrast)
* [MTF](https://github.com/EllenWasbo/ImageQC/wiki/NM-tests#mtf)
* [Radial profile](https://github.com/EllenWasbo/ImageQC/wiki/NM-tests#radial-profile)

## Energy spectrum
Probably for Siemens e-cam/symbia only: Load text file (.txt) with energy curve to calculate the energy resolution.

The energy resolution is calculated based on an interpolated curve or a gaussian fit to the measurements. Typically the interpolated curve have a higher maximum than the gaussian fit. This will affect the half-max value and thus the FWHM value and finally the energy resolution.

## Uniformity
Calculate mean and standard deviation for a central and four periferal circular ROIs. We use this for WB scans.

## Scan speed
Plot a vertical profile for a whole body scan with source attached to the detector. The profile can be avareged over a given width and median filtered to remove noise.

## Contrast
Use the image where the spheres of the Jaszczak phantom are clearest visible. Correct the rotation (da) to get the axis y-axis over the largest sphere. The background is caluclated and minimum value is found for all spheres to calculate the contrast (= (background - minimum value) / background).

## MTF
MTF can be calulated from
* Point (intentionally for 2d planar, but slice by slice in tomo should also work)
* Line (planar: search for line in image, tomo (3d): search for line ~perpendicular to images)
* [Circular edge](https://github.com/EllenWasbo/ImageQC/wiki/MTF-from-circular-edge-on-CT-images) - not sure if this will make any sence in NM...

## Radial profile
To quantify ring artefacts all pixels in the image is sorted on distance to center of image. Then a radial profile is plotted with an optional median filter. The contrast of the rings can be used to quantify the artifacts. This should be done slice by slice as the artifacts may differ from slice to slice.