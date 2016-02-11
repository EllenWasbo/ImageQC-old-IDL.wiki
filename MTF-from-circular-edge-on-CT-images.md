_References:_

Principle based on:

[Baer R.L., The Circular-edge Spatial Frequency Response Test, SPIE Proc 5294 (2003)](
http://www.kilopixel.net/publications/EI5294-11.pdf)

Read more here about use of this principle for CT phantoms and iterative reconstructions:

[Richard et al, Towards task-based assessment of CT performance, Med Phys 39:7 (2012), pp4115-22
](http://www.ncbi.nlm.nih.gov/pubmed/22830744)

[Takenaga et al, MTF measurement of CT images by use of a circular edge method with a logistic curve-fitting technique, Radiol Phys Technol (2015) 8:53-59](http://www.ncbi.nlm.nih.gov/pubmed/25142743)

To minimize noise in these MTF measurements there are several options that all can be used alone or in combination in ImageQC:
* Sampling from more than one Slice
* Removing noise from the tails of LSF
* Curvefitting of LSF from a smoothed ESF and subsequent correction of this smoothing

NB:
