QuPath can handle a wide range of image formats, including many whole slide formats.  These include:

* Whole slide image formats supported by [OpenSlide](http://openslide.org):
    * Aperio (.svs, .tif)
    * Hamamatsu (.vms, .vmu, .ndpi)
    * Leica (.scn)
    * MIRAX (.mrxs)
    * Philips (.tiff)
    * Sakura (.svslide)
    * Trestle (.tif)
    * Ventana (.bif, .tif)
    * Generic tiled TIFF (.tif)
* ImageJ TIFF
* JPEG
* PNG

The OpenSlide list was copied from the [OpenSlide website](http://openslide.org).  However, note that the support for all formats using OpenSlide may not be complete.  For example, OpenSlide can only return 2D RGB images for all formats - even if the original data was (for example) a z-stack.

## Other image formats

### Using Bio-Formats

The popular [Bio-Formats library](http://www.openmicroscopy.org/site/products/bio-formats) can support reading a much [wider range of image formats](http://www.openmicroscopy.org/site/support/bio-formats5.2/supported-formats.html) - including many microscopy formats.

The [QuPath Bioformats extension](https://github.com/qupath/qupath-bioformats-extension) provides a way of using Bio-Formats with QuPath.


### Using ImageJ

Alternatively, for other types of data (e.g. 16-bit, multichannel/multidimensional fluorescence images) then one approach is to convert these to TIFF using [ImageJ](http://imagej.net).  In this case, QuPath will use ImageJ itself to read the images - which means that calibration information (i.e. pixel sizes) should be preserved.

However, this is only appropriate for small images, since ImageJ does not support whole slide data directly.


### Notes on JPEG-XR

### Zeiss CZI

Currently, the ```.czi``` files saved by Zeiss whole slide scanners cannot be read with either OpenSlide or Bio-Formats, due primarily to the JPEG-XR compression used.  Therefore, there is unfortunately no way to read them into QuPath... yet.

However, thanks to recent developments [this situation should change soon](https://www.openmicroscopy.org/site/news/jpeg-xr-compression-support-coming-to-bio-formats).


### MRXS

Some MRXS files may also use JPEG-XR compression, which [OpenSlide does not currently handle](https://github.com/openslide/openslide/issues/184).

If you encounter problems with MRXS images within QuPath whereby only the low-resolution version of the image is readable, this may be the source of the problem.  If so, to be able to open the images in QuPath you could try:
* changing your settings when saving your images in the first place to avoid JPEG-XR (regular JPEG compression should work), or
* opening the images within [Pannoramic Viewer](http://www.3dhistech.com/pannoramic_viewer) and exporting (all or part of the image) to an alternative format that does not use JPEG-XR