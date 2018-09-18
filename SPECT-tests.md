* [MTF](https://github.com/EllenWasbo/ImageQC/wiki/SPECT-tests#mtf)
* [Radial profile](https://github.com/EllenWasbo/ImageQC/wiki/SPECT-tests#radial-profile)
* [Contrast](https://github.com/EllenWasbo/ImageQC/wiki/SPECT-tests#contrast)

## MTF
MTF can be calulated from
* Point-source (one image)
* [Line-source (in ~z-direction)](https://github.com/EllenWasbo/ImageQC/wiki/MTF-from-wire-or-capillary-tube)
* Edge (see no use for this in SPECT, but has kept it for simplicity copied from NM planar)
* [Circular edge](https://github.com/EllenWasbo/ImageQC/wiki/MTF-from-circular-edge-on-CT-images) might be useful for a cylindrical homogeneos phantom or cylindrical object in phantom.

## Radial profile
To quantify ring artefacts all pixels in the image is sorted on distance to center of image. Then a radial profile is plotted with an optional median filter. The contrast of the rings can be used to quantify the artifacts. This should be done slice by slice as the artifacts may differ from slice to slice.

## Contrast
Use the image where the spheres of the Jaszczak phantom are clearest visible. Correct the rotation (da) to get the axis y-axis over the largest sphere. The background is caluclated and minimum value is found for all spheres to calculate the contrast (= (background - minimum value) / background).