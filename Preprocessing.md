## Estimate stain vectors

*Estimate stain vectors* is used to help improve the stain separation in brightfield images.

### Background

QuPath makes use of *color deconvolution* for stain separation, as introduced by Ruifrok and Johnston:

> Ruifrok, A C, and D A Johnston. 2001. “Quantification of Histochemical Staining by Color Deconvolution.” Anal Quant Cytol Histol. 23 (4): 291–99. http://www.ncbi.nlm.nih.gov/pubmed/12610362.

Gabriel Landini has also provided a very useful ImageJ plugin to implement color deconvolution, as described [here](http://www.mecourse.com/landinig/software/cdeconv/cdeconv.html).  This is **highly** recommended reading, particularly as a warning against over-interpreting measurements made from DAB staining.

Fundamentally, color deconvolution works to digitally separate up to three stains from an RGB image.  To do so, it is necessary to know:

* The background values for each RGB channel (red, green and blue)
* A *stain vector*, which characterizes the color for each stain

The purpose of *Estimate stain vectors* is to help identify these values, so that color deconvolution can do its job well.


### Running the command


### Questions & Answers

#### Why does *Estimate stain vectors* matter?

If the stain vectors are wrong, then commands that make use of cell detection (e.g. cell detection) may perform badly, because information from different stains is being mixed up.

The can also lead to strange or impossible results, such as cells being measured as having 'negative' amounts of particular stains.

#### When should *Estimate stain vectors* be applied?

This command should be used at the very first stage of analysis, *before* detecting or measuring anything.  This is because measurements are made based upon whatever stain vectors were set when the measurement command was run (i.e. the don't automatically update).

Therefore if you detect cells in an H&E image once, you will get a measurement of *Nucleus: Hematoxylin OD mean* based on whatever stains were set at the time.  If you then run *Estimate stain vectors* and run cell detection again, then your cells may be slightly different - and your measurements too.

#### Do I need to apply *Estimate stain vectors* to every image?

No.  Firstly, running the command at all only makes sense for brightfield images with chromogenic stains (e.g. H&E, or hematoxylin and DAB).

Secondly, if you have a large image set containing multiple images acquired with similar staining, then you are likely to want to estimate the stain vectors only on one 'typical' image, and then use the same vectors across all images.

To do this, you can create a script that sets the stain vectors and applies this across the images.  To do this, select the *Workflow* panel and choose *Create script*.



### Simple tissue detection
