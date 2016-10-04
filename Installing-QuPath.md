Download QuPath for your platform (Windows, Linux, OS X) from the [Releases](https://github.com/qupath/qupath/releases/latest) page and install it 'as normal':

* On **Windows**, double-click the installer
* On **Linux**, download and extract the package
* On **OS X**, drag *QuPath.app* to wherever you want to keep it

Once you have done this, it is a good idea to set the **maximum memory** available to QuPath before starting to analyze any large images.  See [Setting memory limits](Troubleshooting#setting-memory-limits) for more information.

## Troubleshooting

### OS X
On **OS X**, if you see a complaint from *Gatekeeper* that QuPath is unsigned can't be started the first time you try to run it, try right-clicking and select *Open* that way.  This should only be necessary the first time you run - double-clicking as normal should work afterwards.

### Linux
On **Linux**, if you want to be able to read whole slide images using [OpenSlide](http://www.openslide.org) (and you probably do), you need to install *OpenSlide* separately (e.g. using [Synaptic Package Manager](https://apps.ubuntu.com/cat/applications/synaptic/)).