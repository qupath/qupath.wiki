Download QuPath for your platform (Windows, Linux, OS X) from the [Releases](https://github.com/qupath/qupath/releases/latest) page and install it 'as normal':

* On **Windows**, double-click the installer
* On **Linux**, download and extract the package
* On **macOS**, drag *QuPath.app* to wherever you want to keep it

**Once you have done this, it is a good idea to set the *maximum memory* available to QuPath before starting to analyze any large images.  See [Setting memory limits](Troubleshooting#setting-memory-limits) for more information.**

> Note: If you are installing QuPath on a **Mac**, you might also want to install the [macOS extension](https://github.com/qupath/qupath-extension-macOS), so that QuPath can be used as the default viewer for selected file types.

## Troubleshooting

### Windows



**Note that running QuPath on 32-bit Windows is not supported.  Some things may work, but not all features will be available.**

### macOS
On a **Mac**, if you see a complaint from *Gatekeeper* similar to that shown below:

![Gatekeeper](images/installing_gatekeeper.jpg)

**If this happens, try right-clicking on the QuPath icon and select *Open* from the popup menu that appears**.

This alternative method to run QuPath should only be necessary the first time you run it - double-clicking as normal should work afterwards.


### Linux
On **Linux**, if you want to be able to read whole slide images using [OpenSlide](http://www.openslide.org) (and you probably do), you need to install *OpenSlide* separately (e.g. using [Synaptic Package Manager](https://apps.ubuntu.com/cat/applications/synaptic/)).

You may also need to change the permissions to make QuPath executable.

If that fails (or even if it doesn't), the [QuPath Bio-Formats extension](https://github.com/qupath/qupath-bioformats-extension) provides an alternative way to incorporate whole slide support - in addition to support for other kinds of images.

> The current Linux binaries were made on Ubuntu 16.04 by someone with limited Linux experience... advice for how to generate more general, portable distributions (ideally including OpenSlide directly) would be welcome.