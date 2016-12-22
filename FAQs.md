Technically, these questions may not have been asked very frequently.  QuPath has not been available for long, and indeed they may have been asked once or fewer.

Nevertheless, this page contains answers and links to answers.

## Feedback

### I've found a bug. What do I do?
The best thing to do is to add a new [issue on GitHub](https://github.com/qupath/qupath/issues).  This will help keep the bug prominent and tracked until it is fixed.

Alternatively, you could use one of the other ways of getting in contact, described [here](https://github.com/qupath/qupath/wiki/Getting-help).

Whatever method you use, it is *extremely* helpful if you can include the following information:

* the version of QuPath you are using (which should be the latest)
* the operating system you are running on (e.g. Windows 10, macOS 10.12, some flavor of Linux)
* steps to recreate the bug
* any error messages QuPath displays or logs (if none appear, try *View &rarr; Show log* to see if anything more subtle has been recorded)


### I'd like a new feature. What do I do?
As with bugs, it is best to add a new [issue on GitHub](https://github.com/qupath/qupath/issues), or to get in contact through one of the methods described [here](https://github.com/qupath/qupath/wiki/Getting-help).


## Viewing & analysis

### QuPath can't open my image! What can I do?
Firstly, check out the supported formats [here](https://github.com/qupath/qupath/wiki/Supported-image-formats) and check if your image is one of them.

Secondly, try downloading and installing the [Bio-Formats extension](https://github.com/qupath/qupath-bioformats-extension) to see if that helps.

If this does not lead to success, follow the steps for [I've found a bug](https://github.com/qupath/qupath/wiki/FAQs/_edit#ive-found-a-bug-what-do-i-do) - including a check for any error log - in the hope that a solution may be found together.

> Note: since QuPath uses a variety of other libraries to read images, image reading issues may not be solvable within QuPath, and may require either creating or modifying an extension.... but it is worth a try.


### Is it possible to view the slide label?
Yes, see [this answer](https://github.com/qupath/qupath/issues/36#issuecomment-268772402).


### How can I set the display range (brightness/contrast) exactly, and not only with sliders?
Double-clicking on the *Min/Max display* labels should work, as described [here](https://github.com/qupath/qupath/wiki/Changing-colors#setting-the-display-range) (and discussed [here](https://github.com/qupath/qupath/issues/26)).


### Trying to create a detection classifier gives an error. What can I do?
If creating a detection classifier using the default *Classify &rarr; Create detection classifier* command doesn't work, there are two things you can do:

* Select a different classifier from the drop-down menu rather than the *Random trees (default)*
* Try the [Weka extension](https://github.com/qupath/qupath-weka-extension) for an alternative set of classifiers that may be more accommodating

> This issue has been reported on a computer with an Intel Core i3 processor running Windows 64 [here](https://gitter.im/qupath-users/Lobby?at=5852a5fee7bdfe4e2959b0c0), although it is not clear if it occurs elsewhere.

> Since it is not reproducible on any of my test systems, and there are two workarounds, unfortunately it is unlikely to be fixed... and so the use of a different classifier is required.


## Other questions

### Why does QuPath recommend using US English region settings?
For consistency.  Lots of subtle and thorny issues can happen when representing numbers in different ways, in particular when switching between using dots or commas the decimal mark.

For example, ```1,001``` can either be a fairly large number or a small number depending upon where on the world it is read.

In some cases, QuPath has to use the 'dot' representation for decimals (e.g. when scripting), since this is Java's preferred form... and trying to work around this proved too difficult.  However, forcing everyone to use US English for everything (e.g. including exporting results) isn't a perfect solution, especially if other software (e.g. your preferred spreadsheet application) is set up to use something else.

Therefore QuPath does not (currently) insist on its preference for US English... but gives a warning to be **very** cautious about how numbers are represented and interpreted.

There is a more detailed technical description about the issues involved here [here](https://github.com/qupath/qupath/issues/29).