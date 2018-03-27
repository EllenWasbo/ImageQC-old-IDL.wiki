* [The technique in a few Words](https://github.com/EllenWasbo/ImageQC/wiki/MTF-from-circular-edge-on-CT-images#the-technique-in-a-few-words)
* [Minimizing noise in ImageQC](https://github.com/EllenWasbo/ImageQC/wiki/MTF-from-circular-edge-on-CT-images#minimizing-noise-in-imageqc)
* [Warning air and high noise](https://github.com/EllenWasbo/ImageQC/wiki/MTF-from-circular-edge-on-CT-images#warning)

## The technique in a few words
The principle of MTF from slanted edge frequently used for xray images is used to obtain presampling by sorting the pixel values by its distance to the edge. The same presampling effect can be obtained from a circular edge by sorting the pixel values by distance to the center of the circle. For CT this is convenient as CatPhan contain cylindrical sensitometric targets. Also, as described by [_Richard et al_](http://www.ncbi.nlm.nih.gov/pubmed/22830744), for iterative reconstruction the MTF is dependent on contrast and thus this technique can be used to explore this dependency.

_References:_

Principle based on:
* [_Baer R.L., The Circular-edge Spatial Frequency Response Test, SPIE Proc 5294 (2003)_](
http://www.kilopixel.net/publications/EI5294-11.pdf)

Read about others implementation of this principle for CT phantoms and iterative reconstructions:
* [_Rolstadaas L, Wasbø E, Variations in MTF and NPS between CT scanners with two different IR algorithms and detectors, Biomed. Phys. Eng. (2018) Express 4 025009_](http://iopscience.iop.org/article/10.1088/2057-1976/aa99ea/pdf)
* [_Richard et al, Towards task-based assessment of CT performance, Med Phys 39:7 (2012), pp4115-22_](http://www.ncbi.nlm.nih.gov/pubmed/22830744)
* [_Takenaga et al, MTF measurement of CT images by use of a circular edge method with a logistic curve-fitting technique, Radiol Phys Technol (2015) 8:53-59_](http://www.ncbi.nlm.nih.gov/pubmed/25142743)

## Minimizing noise in ImageQC

To minimize noise in the MTF measurements from circular edge there are several options that all can be used alone or in combination:
* [Sampling from more than one slice](https://github.com/EllenWasbo/ImageQC/wiki/MTF-from-circular-edge-on-CT-images#sampling-from-more-than-one-slice)
* [Curvefitting of a smoothed LSF and subsequent correction of this smoothing](https://github.com/EllenWasbo/ImageQC/wiki/MTF-from-circular-edge-on-CT-images/_edit#curvefitting-of-lsf)
* [Removing noise from the tails of LSF](https://github.com/EllenWasbo/ImageQC/wiki/MTF-from-circular-edge-on-CT-images/_edit#removing-noise-from-the-tails-of-lsf)

### Sampling from more than one slice
Data from all marked images or all images (if none marked) are sampled together. If you want MTF slice by slice you will need to repeat for each image and keep only one image marked at the time.

Be aware that a cylinder should be accurately aligned with the central axis when sampling from many images. A misalignement might blur the total MTF. Watch the overlayed x/y profiles to detect a skew.

### Curvefitting of LSF
The edge spread function (ESF) is temporarly smoothed by a gaussian smoothing filter (hardcoded at the moment with sigma equal to half the original pixelsize). Then the LSF will be fitted to a double gaussian (it is double to allow for edge enhancement). The MTF is calculated from the fourier transform of this double gaussian function and corrected by the fourier of the temporary smoothing filter. Compare the gaussian fit with the smoothed LSF to verify the fit (plotting LSF). Compare the gaussian MTF to the discrete MTF to verify the gaussian MTF. A difference might reflect a incorrect fit or a successful noise-reduction.

### Removing noise from the tails of LSF
To remove noise from the tails of the discrete LSF one can fade out and cut the curve. The curve starts to fade out a distance (A x FWHM) from the center of LSF and fades gradually off an additional distance (B x FWHM). A and B is set by the user. For relatively sharp filters I have good experience With A=2 and B=1.

## Warning
With a cylinder of air or cylinder in air: Note that with a very noisy image and/or edge enhancement you might get a cutoff in your signal for pixels supposed to have values lower than -1024. Watch the sorted pixel values to detect truncated signal (se illulstration) and don't use those results. The LSF will be asymmetric, though fitted to a symmetric double gaussian. The MTF will be underestimated. We tend to use the Teflon insert when cheching the MTF routinely.

In this figure the white dots are sorted pixelvales for the air cylinder in Catphan imaged with thin slices and sharp filter. The image is noisy, but the noise is truncated in air for values lower than -1024 HU. The edge spread function is affected by this and the results should not be used.
![airtruncated](https://cloud.githubusercontent.com/assets/16964680/21638143/525fd2b0-d26a-11e6-8e55-2d02c52e9bac.png)

