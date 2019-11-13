The active image is fitted to the 500x500 window. This window has limited options when it comes to visualization of the data and in some situations alias-artefacts is caused by not showing the original resolution. To change the size of the image and use more sofisticated visualization tools open the image in [another visualizer](https://github.com/EllenWasbo/ImageQC/wiki/Visualization#open-in-another-visualizer). What you can do directly in the ImageQC-display is change [window level](https://github.com/EllenWasbo/ImageQC/wiki/Visualization#window-level), change [colortable](https://github.com/EllenWasbo/ImageQC/wiki/Visualization#colortable) and [hide annotations](https://github.com/EllenWasbo/ImageQC/wiki/Visualization#hide-annotations).

# Window level
Window level found from the header in first loaded DICOM image is used for all loaded images. If window level is not set in the DICOM header window min and max is set to [-200, 200].
Window level can be changed by 
* editing directly the min/max or center/width values
* draging the left mouse-button (left/right = increasing/decreasing width, up/down = increasing/decreasing center value)
* use right mouse-button to drag a rectangle in which min/max define the window level
* ![button](https://github.com/EllenWasbo/ImageQC/blob/master/images/minmax.bmp) to set min/max to min/max in active image
* ![button](https://github.com/EllenWasbo/ImageQC/blob/master/images/meanstdev.bmp) to set center to mean in active image and width to 2 x stdev in active image
* DCM button to set center and width as defined in the DICOM header of the currently active image

# Colortable
As default the colortable is grayscala black (min value) to white (max value). Mouseclick on the colorbar to get the other options (reversed grayscale and colors typically used in nuclear medicine).
![BW](https://github.com/EllenWasbo/ImageQC/blob/master/images/ctGrayScale.bmp)
![Hot Iron](https://github.com/EllenWasbo/ImageQC/blob/master/images/ctHotIron.bmp)
![Hot Metal Blue](https://github.com/EllenWasbo/ImageQC/blob/master/images/ctHotMetalBlue.bmp)
![PET colors](https://github.com/EllenWasbo/ImageQC/blob/master/images/ctPETcolors.bmp)

# Annotations
For the different tests there will be ROI displayed as annotations. For tomographic images also the z-position is displayed as an annotation. To view the images without annotations chech the "Hide annotations" box.

# Open in another visualizer

## iImage
Both the active image and the image in the "Image Result" tab can be sent to the IDL tool iImage. ![ax](https://github.com/EllenWasbo/ImageQC/blob/master/images/ax.bmp)
For the full image stack (with tomographic images) a saggital ![sag](https://github.com/EllenWasbo/ImageQC/blob/master/images/sag.bmp) or coronal ![cor](https://github.com/EllenWasbo/ImageQC/blob/master/images/cor.bmp) image corresponding to the crosshair-center can be sent to iImage.
In some situations one might want to visualize a sum of several images. The sum of all marked images can then be sent to iImage. ![BW](https://github.com/EllenWasbo/ImageQC/blob/master/images/sum.bmp)

## 3D using Slicer3
For tomographic images there is 3d visualization options throught the IDL tool [Slicer3](https://www.harrisgeospatial.com/docs/slicer3.html). This is not a very intuitive tool to use so go to the link to read more on how to use it.

Visualizing the hard stuff in CatPhan fx:
<img src="https://user-images.githubusercontent.com/16964680/44081576-50fb10d8-9faf-11e8-9348-62197380c23f.png" heigth="200">

## Movie
The option to visualize all loaded images as a movie was added with the rotating MIP in mind, but this could be used for any images if desirable. ![play](https://github.com/EllenWasbo/ImageQC/blob/master/images/play.bmp)