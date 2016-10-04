QuPath was written by a researcher who was (and is) a big fan of ImageJ, and who has used it rather a lot.

Because of this, there is a considerable amount of ImageJ inspiration that has gone into QuPath's design, and a conscious decision made to try to make QuPath more immediately accessible to someone with ImageJ experience.  This ranges from the design of the icons in the toolbar to the choice of some shortcuts.

Part of ImageJ's success comes from its fantastic extensibility, as seen in the [huge range of plugins that have been written for it](https://imagej.nih.gov/ij/plugins/index.html) and the success of [Fiji](http://fiji.sc) as an ImageJ distribution for the life sciences.  In fact, QuPath started life as a collection of ImageJ plugins that aimed to extend it for digital pathology, but over time the situation flipped around... so that QuPath was rewritten from scratch as a completely new application, which uses ImageJ as a plugin.

> Note: Currently, QuPath only integrates directly with the 'original' [ImageJ](http://imagej.nih.gov) - and not with [ImageJ2](http://www.imagej.net).

There's a lot that QuPath can do that ImageJ can't, especially when it comes to working with whole slide images and object classification.  But it works the other way too: there's also a lot that's possible with ImageJ, but which isn't possible with QuPath alone.  Fortunately, since they are both open source, it's not necessary to choose one or the other - and they can be used together.

Finding ImageJ commands
-----------------------
The commands described here are accessible from the *ImageJ toolbar button* in QuPath.
<center>
![Complex hierarchy](images/imagej_toolbar.jpg)
<div style="font-style: italic;" >ImageJ menu in the QuPath toolbar.</div><br/>
</center>

> Note: This button will only be available if you have the ImageJ extension installed.  But since it's included by default in the main QuPath distribution, you probably do.


Launching ImageJ from QuPath
----------------------------
In general, ImageJ can't open whole slide images directly - the images are just too big (often up to 40 GB when uncompressed), and ImageJ requires all that to be read into the computer's RAM.  QuPath gets around this by quickly pulling out only the bits of the image that it needs at any one moment, and remembering what it has seen before for long enough to ensure good performance.

Using the excellent [Bio-Formats plugin](https://www.openmicroscopy.org/site/support/bio-formats5.1/users/imagej/) it's possible to open some cropped regions of whole slide images within ImageJ, but this involves entering the coordinates for the desired region - which isn't always very easy to do.

The alternative is to open the image within QuPath, and interactively draw an annotation around any region of interest.  Then by clicking on the *Send region to ImageJ* command <img src="images/icons/Extract_image.png" width="25px"/>, ImageJ can be launched and passed the pixels from within the selected region.  Like ImageJ, QuPath can make use of Bio-Formats to enable support for all the same file formats.

When running *Send region to ImageJ* it is also possible to control the *downsampling* of the region that is passed.  Here, higher numbers indicate smaller images or, equivalently, lower magnification.  If the downsampling factor is 1, then the full resolution image will be sent.  If it is 2, then the width and height will both be divided by 2 and the image rescaled accordingly.

Finally, this also works with color transforms and with objects.  For example, using the *Brightness/Contrast...* dialog (or by pressing one of the numeric keys) it is possible to apply color deconvolution or to digitally separate the stains.  Running *Send region to ImageJ* then will pass the *transformed* pixels, not the raw values.  If there are QuPath objects within the region selected, these will be converted to ImageJ ROIs and passed as well.

> There is also a *Send snapshot to ImageJ* <img src="images/icons/Screenshot.png" width="25px"/>.  This will also launch ImageJ, this time giving it a screenshot from the current viewer instead of raw pixel values.


Accessing ImageJ plugins
------------------------
One application of passing image regions to ImageJ is simply to use ImageJ's commands to save the image regions or to create figures.  But it can also be helpful to apply some extra processing within ImageJ, including external plugins such as [ImmunoRatio](http://jvsmicroscope.uta.fi/sites/default/files/software/immunoratio-plugin/index.html).

Because QuPath keeps its own version of ImageJ internally, which does not match with any one you might have installed elsewhere on your computer, it won't necessarily have immediate access to the plugins you want.  However, you can set QuPath's ImageJ to use whichever plugins directory you like - including the plugins directory for an existing ImageJ.



Sending objects
---------------
Sometimes, after you've got an image into ImageJ and done some processing there, you might want to get some information back.  Currently, there are two custom ImageJ plugins provided by QuPath that will allow you to do this.

#### Send ROI to QuPath
This will take whichever ROI is currently active in ImageJ, and send it to QuPath as an annotation object.

#### Send Overlay to QuPath
This will take all ROIs on the current ImageJ overlay, and send them back to QuPath as either annotation or detection objects.  Furthermore, the measurement list for each object can optionally be populated by ImageJ measurements, according to ImageJ's *Analyze &rarr; Set Measurements* specifications - in the same ways as this command is used to specify measurements for the *Analyze &rarr; Analyze Particles...* command.


Running macros
--------------
Another advantage of ImageJ is its [macro language](http://rsb.info.nih.gov/ij/developer/macro/macros.html), which enables automation in a similar way to QuPath's scripts.  Using this, it's possible to develop custom detection algorithms to apply.  However, applying these one by one via copious use of the *Extract region* command would quickly become tiresome.

Here, QuPath offers an *ImageJ macro runner*.  This enables any ImageJ macro to be run based on extracting image regions from one or more QuPath objects, and optionally return annotations or detections.

Together, these integration features add up to both enabling ImageJ to operate with support for whole slide images, and providing QuPath with a wide-range of pixel-based functionality to supplement its existing object-based tools.


> **Technical note:** QuPath's user interface is written using **JavaFX**.  ImageJ primarily using **Java AWT**.  JavaFX and AWT don't live very happily with one another.  Each of these has a particular thread used for interacting with the GUI... and it's a different thread in each case.  This can lead to some stability problems or errors appearing.  It is also one of the reasons why (currently) it's not possible to run ImageJ macros in parallel from within QuPath... only sequentially.

> The data exchange functions within QuPath try to take care of this using the *Platform.runLater* and *EDT.involveLater methods*.  Any developer looking to develop any further ImageJ plugins or QuPath extensions to share data will need to be cautious about this too.

> Finally, JavaFX vs. AWT is the cause of an **irritating bug** within QuPath whereby the ImageJ menubar is appended to the end of the QuPath menubar whenever ImageJ is launched - and it doesn't go away easily.  Any fixes for this issue would be much appreciated...