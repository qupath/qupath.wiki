

## Instant color transforms


This is particularly useful when working with fluorescence images: simply type the number corresponding to a channel, and that channel can be turned on or off immediately.


## The *Brightness/Contrast* tool

The key to more controlled adjustment of how an image is displayed - and also to understanding what happens when a number is typed - lies in the *Brightness/Contrast tool* <img src="images/icons/Contrast.png" width="25px"/> (also under *View &rarr; Brightness/Contrast*).

### Applying color transforms

Upon opening, the *Brightness/Contrast tool* shows a list of possible color transforms that can be applied to view the image, alongside a checkbox indicating whether the transform is 'Selected' (i.e. currently in use) or not.  The contents of this list depend upon the type of image that is open, e.g. whether it is brightfield or fluorescence.

As an example, consider the brightfield image below.  When first opened, *Original* at the top of the list is the only transform that is marked as *Selected* - this really just shows the image in the most 'conventional' way.

**Image**

Clicking on the next checkbox down, beside *Hematoxylin* then turns on the hematoxylin transform.  Technically, QuPath is applying color deconvolution to digitally separate the hematoxylin optical densities and display these.

**Image**

By default, the hematoxylin information is shown using colors related to what QuPath expects hematoxylin to typically look like.  Checking *Show grayscale* results in the same information being depicted with shades of gray instead.

**Image**

Next on the list for this image is *DAB*.  Similar to with *Hematoxylin*, color deconvolution is applied in an effort to separate out the DAB information.

**Image**

Color deconvolution (typically) separates an image into three channels, of which *Hematoxylin* and *DAB* are two.  The *Residual* option is the third channel, which can be considered to be the leftover information not assigned to one of the other channels.  If only two stains are present in the image, values in the residual image should generally be small, noisy and not very meaningful.

If this is not the case, it implies either the presence of something in the image that does not match with the other stains, or that QuPath's estimate of the 'true' color of the stains is off.  Fixing the latter case is the purpose of the *Analyze &rarr; Preprocessing &rarr; Estimate stain vectors* command.

**Image**

The *Optical density sum* transform effectively makes the value of each pixel depend upon the total amount of stain present - irrespective of which stain it is.  It tends to make a brightfield image look rather like a fluorescence image, but with particularly low values (typically < 2.5).

**Image**

*Reconvolve standard stains* performs some color normalization.  It first separates the stains (with color deconvolution again), and then reassembles a new image using 'standard' colors for the stains that were present - omitting the residual.  Alongside the *Estimate stain vectors* command, this can help standardize the appearance of images that were stained differently, or scanned on different scanners.

> Note that the normalization of *Reconvolve standard stains* is purely for visual purposes.  Processing (e.g. cell detection) is still applied to the raw data.

**Image**

Various other transforms are available for brightfield images, including simply separating out the red, green and blue channels.


### Shortcut keys


### Setting the display range