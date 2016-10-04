Counting is a common task in pathology, and in bioimage analysis more generally.

This section describes how QuPath can be used to *manually* count cells of different types - here, *positive* (brown) and *negative* (blue) tumor cells stained for Ki67.

> Note: The Ki67 image used in several of the figures below is from the [OpenSlide freely-distributable test data (OS-2.ndpi)](http://openslide.cs.cmu.edu/download/openslide-testdata/Hamamatsu/).

The tools described here can be used for all kinds of manual counting tasks.  However, we will return to this application in the sections [[Detecting objects]] and [[Classifying objects]] to show how more sophisticated tools within QuPath can be used to automate some or all of the specific task of cell counting.

#### Ki67 (OS-2.ndpi)
![Ki67 image](images/counting_image.jpg)


## Manual cell counting

### Choosing a region
The first task is to find a suitable region in which cells should be counted, using the controls described in [[Viewing images]] to browse around the slide.

#### Selected region for counting
![Ki67 counting region](images/counting_region.jpg)

Having done this, it is optional - but helpful - to overlay a grid on top of the image to assist with counting in a fixed area.  This can be done simply by clicking the **Show grid** toolbar button <img src="images/icons/Grid.png" width=25 />.

#### Applying a counting grid
![Counting grid](images/counting_grid.jpg)

If necessary, the grid spacing can be adjusted with *View &rarr; Set grid spacing*.

#### Set counting grid spacing
![Setting grid spacing](images/counting_grid_size.jpg)


### Clicking cells
To begin counting in earnest, choose the **Point tool** in the toolbar <img src="images/icons/Points.png" width=25 />.  This will automatically open up a *Counting panel* containing a list of separate point annotations.  You can then begin to click on the image, and a point will be created for each click.  Note: at this stage, you should only click on cells that are of the same class (e.g. positive).

#### Starting to count
![Starting to count](images/counting_manual_start.jpg)

After you have clicked for a while, you may want to start counting cells of a different class (e.g. 'negative').  Pressing the *Add* button in the counting panel will start a new annotation to collect your new set of points, but it's likely you'll want to distinguish between points more clearly.  You can do this by double-clicking on an entry in the counting panel, and setting a more informative name and color.  Whenever you click on the image, you will add points to whichever entry in the list is selected.

#### Continuing counting
![Continuing to count](images/counting_manual_continued.jpg)


### Saving & exporting
Once you're finished, you may only need to read off the number of points from the list.  If you [save the image data as normal](First steps.md), the points will be included in the *.qpdata* file and can be recovered that way if necessary.  This is the preferred method of saving if you want to contain working on the data with QuPath.

However, you can also select the *Save points* option in the counting panel if you would like to export the coordinates of all your points for import elsewhere.  This will save the coordinates in a simple tab-delimited format that may be useful to get the data into another software application.


### Tips for more effective counting
Manual counting is generally not very pleasurable - although it can be necessary when considerable human expertise is needed.  The following tips and hidden features may help (note: they assume that you have selected the <img src="images/icons/Points.png" width=25 /> tool).
* If you click on an existing point, within the same collection of points currently selected in the counting panel list, you can drag the point to move it to a new location.
* If you click on an existing point, within the same collection of points currently selected in the counting panel list, while holding down the *Alt* key, the point will be deleted.
* If you click on an existing point, within the *a different* collection of points to the one currently selected in the counting panel list, while holding down the *Alt* key, *the collection of points containing the one that was clicked will become selected*.  This gives a fast way to switch between counting e.g. positive and negative cells, without needing to go back to the list - just *Alt + click* on the nearest cell belonging to the collection you want to switch to.
* If you aren't sure if you've made some errant click elsewhere in the image, select *Show point convex hull*.  This will draw a shape around all the points you've drawn - which can help determine if there is a wild outlier somewhere else.


#### Counting & convex hulls
![Convex hull](images/counting_convex.jpg)
Turning on the convex hull reveals that a positive cell (red) must have been clicked somewhere way out to the right - beyond the current field of view.  Most likely this was a point that was clicked in error.

<!--

## Semi-automated cell counting

Manual counting requires considerable time and patience - and can suffer from a lack of reproducibility.  For these reasons, a semi-automated method can be strongly preferable - if the accuracy is sufficient.

### Draw an annotation
Semi-automated counting in QuPath first requires one or more annotations in which the counting will be performed.

Here, an annotation object was created firstly by using the **Wand tool** <img src="images/icons/Wand.png" width=25 />, and then subsequently cleaning up the region with the **Brush tool** <img src="images/icons/Brush.png" width=25 /> (along with pressing *Alt* to remove undesirable regions).

<center>
![Counting region](images/counting_semi_region.jpg)
<div style="font-style: italic;" >Selecting a region for counting</div><br/>
</center>


### Run a cell detection command
The next step is to actually run the cell detection.

QuPath has several cell detection commands; for Ki67, the most preferable is likely to be *Analyze &rarr; Cell analysis &rarr; Positive Nucleus Detection*.  Upon running this on a small region of interest, the total number of cells and percentage of positive cells is shown immediately.  With the command window still open, it's possible to check the markup to ensure that the correct cells have been detected - and to try adjusting settings (e.g. to vary the *Positive threshold* value at the bottom) if not.

<center>
![Positive cell detection](images/counting_semi.jpg)
<div style="font-style: italic;" >Positive cell detection<div><br/>
</center>


### View and export results
Because cell detection gives detection objects (rather than points), these can be handled as normal within QuPath, i.e. examined in the object panel or summarized in a results table.  Each detection also has a list of measurements made, which may or may not be useful.

<center>
![Cell counting results](images/counting_semi_results.jpg)
<div style="font-style: italic;" >Viewing cell counting results</div><br/>
</center>

However if for some reason you would like to have the benefits of automated detection combined with the flexibility of manual counting (using points), you can convert your detections to points.  To do this, simply select the **Points tool** <img src="images/icons/Points.png" width=25 /> again, and select *Convert detections to points*.

> Be warned: it's not possible to go the other way, and convert points back to detections.  Therefore if you might want to go back, be sure to save your detections first.

<center>
![Cell counting converted](images/counting_semi_converted.jpg)
<div style="font-style: italic;" >Cell detections converted to points</div><br/>
</center>


-->
