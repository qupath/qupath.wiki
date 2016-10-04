## Exporting results tables
Results tables can be generated using the commands described in the [[Detecting objects]] section (e.g. [here](Detecting-objects#view-cell-by-cell-results), using the *Measure* menu or *Table* toolbar button <img src="images/icons/Table.png" width=25 />.  These tables have an option to *Save* the contents of the table.  This will produce a text file that can be imported into other applications, such as a spreadsheet.

> Beware of exporting huge tables containing millions of measurements as text!  The export can take a long time, and the resulting files can be huge.  It is generally more useful to export summary measurements this way (e.g. annotations, TMA cores).  If detections are needed, they could be exported more selectively or flexibly by writing a script - see [[Introduction to scripting]].

![Cell detection results table](images/ki67_detecting_results_detections.jpg)

## Exporting snapshots

*Snapshots* are basically equivalent to screenshots, but cropped to only include all or part of the QuPath window.  They are particularly useful for creating documentation (such as throughout this Wiki).

### Window snapshot

*File &rarr; Export snapshot... &rarr; Window snapshot* will export a screenshot of the main QuPath window as it currently appears - including toolbar etc. if visible.

To copy the window snapshot to the system clipboard, rather than save it as a file, choose *Edit &rarr; Copy window to clipboard* instead.

![Export window](images/ki67_export_window.jpg)


### Viewer snapshow

*File &rarr; Export snapshot... &rarr; Viewer snapshot* will export of a screenshot of whatever appears in the currently-active image viewer, but without all the other adornments of the *Window snapshot*.

To copy the viewer snapshot to the system clipboard, rather than save it as a file, choose *Edit &rarr; Copy view to clipboard* instead.

![Export viewer](images/ki67_export_viewer.jpg)


## Exporting image regions

*Exporting image regions* provides a means to export (RGB) pixel data as a new image, with control over the resolution of the export.  This is particularly useful for creating figures, or for extracting smaller regions from a whole slide image for use or analysis elsewhere.

> Note: It is currently only possible to export small image regions, and without pixel calibration data (i.e. pixel size in microns).  Also, it is *not* possible to export a full whole slide image using QuPath.

> If pixel calibration information is needed in the exported image, or non-RGB pixel values, consider instead [sending the image region to ImageJ](Working-with-ImageJ), and then using ImageJ's save/export commands to create a TIFF file.

### Export image dialog box
If you select *File &rarr; Export image region*, you will be presented with a dialog box to customize the export.

![Export image dialog](images/ki67_export_dialog.jpg)

* **Export format**, which controls the output file format
   * JPEG - smaller file size, but with some loss in quality
   * PNG - larger file size, but with best quality
* **Downsample factor**, which controls how much to scale the image down.  Note that the output image size is estimated, and if the image is not scaled down then sometimes the resulting file may be too large (in which case QuPath will give a warning).
* **Include overlay**, which controls whether objects are drawn on top of the exported image or not

### Export image with overlay
![Export image with overlay](images/ki67_export_with_overlay.jpg)

### Export image without overlay
![Export image without overlay](images/ki67_export_no_overlay.jpg)