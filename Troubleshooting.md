

## Setting memory limits
Working with large, whole slide images can require a large amount of memory (RAM).

Often, the image could be up to 40 GB uncompressed - but fortunately you don't need this much RAM to work with it, since QuPath is designed to handle things more efficiently.  If you just want to view such an image, QuPath could perform well with as little as 1 GB of memory available.  But for analysis that involves detecting and measuring many hundreds of thousands of cells, you probably want at least 4 GB RAM *just for QuPath* (i.e. your computer would need to have more so that it can run everything else it needs at the same time).  The more memory you can give it, the better.

When QuPath is installed at started for the first time, it will allow itself a default amount of the memory available.  You can adjust it by changing the *Max memory (MB)* setting in QuPath's *Preferences* <img src="images/icons/Cog.png" width="25px"/>.

**Note: you will need to restart QuPath for the new memory setting to take effect.**

<center>
![Setting max memory preference](images/prefs_memory.jpg)
<div style="font-style: italic;" >Setting the maximum memory for QuPath.</div><br/>
</center>

There are three main things to note about this setting:

* The setting is in megabytes (rather than gigabytes), so if you want approximately 4 GB you should type 4000 (in truth, you'll probably get a bit less after conversion).
* You want to make sure the value you enter leaves your computer enough RAM to do everything else it needs.  So if you only have 4 GB RAM, then you should restrict QuPath to something much less (e.g. 2 GB... or 2000 MB).  This may limit your ability to do complex analysis, but it should be fine for viewing images and making some measurements.
* One of the things that uses most memory is when you run memory-intensity commands in parallel, e.g. to detect cells.  If you're struggling with not having enough RAM for your analysis to complete successfully, you can instruct QuPath to try doing fewer tasks in parallel by reducing the *Number of processors for parallel commands* setting.  By default, this uses all the processors you've got - but that might be too much.  (Incidentally, increasing this value above the number of processors you have is probably not a good idea.)