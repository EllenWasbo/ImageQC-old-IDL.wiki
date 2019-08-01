To calculate MTF from a wire (in CT) or a capillary tube (SPECT) the following method is used:

- For each image in the selection the center position of the wire is found.
- When CT mode is used, the background is found from the average over the pixel in lower right corner of all images in the selection.
- When SPECT mode is used, the background is assumed to be zero.
- Next the summed profile in x and y is calculated for each image and the background is subtracted and the profiles is divided by the sum of the (sub)matrix (i.e. LSF in x and y direction).
- All LSF profiles (x and y) are combined to one dataset and are sorted by their corresponding distances to the center position.
- This resulting LSF with inequally spaced resolution is converted by interpolation to a LSF of equally spaced resolution, namely one tenth of the pixelsize.

When analysing it is a good idea to verify the data used looking at the sorted pixel values. Below is an example where an axial (not helical) CT series of a wire is aquired. There are 3 images in total and they should all be quite similar, but for some reason one of the outer images have lower values in general (~ 2 HU lower) and higher maximum (5850 HU vs 5630 and 5620 HU). This is an interesting issue in itself which could be further analysed, but we will leave the why and consentrate on how this affects the analysis, and how it can be discovered.

Remember to control that the maximum value is not 3071 HU (set window level to min/max to easily check this). If the maximum is 3071 HU, you should use an extended CT scale (typically required for sharp filters). Or else the LSF will be degraded and your MTF measurements will be wrong.

Notice the sorted pixel values below. There are some regular zigzag-pattern on the curve. This is because the values of all three images are sorted by distance to center of peak and alternate between the values (black dots) of the two similar images and the one image that differs.
![image](https://user-images.githubusercontent.com/16964680/45679805-afb1df80-bb39-11e8-8ed3-16b103c79fb2.png)

Now the first image is deselected and the analysis is performed on only two images (a strangly small number for analysing a wire, but we will leave it so for this example). Now the sorted pixel values are still alternating, but at a much lower extent. Notice that the scale is also lower, corresponding to the lower values of the graph above. The constancy of the results are also much higher (at least for the very few results I have at hand at the moment).
![image](https://user-images.githubusercontent.com/16964680/45680178-8e9dbe80-bb3a-11e8-8891-03a7b21092c0.png)

I would leave such differing images out of the selection. I guess this would be less of a problem for example with helical images.
