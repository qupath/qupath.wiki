As you may have seen, documentation here is patchy (starts off complete, but peters off towards the middle) and the 'release' still claims to be 'beta'.

The following is a very broad overview of what is planned over the next few months:

### Early October 2016

* ~~Add pre-release version of QuPath to GitHub for early testing & feedback~~ (done [here](https://github.com/qupath/qupath/releases))
* ~~Set up user forum~~ (a [Google group](https://groups.google.com/forum/#!forum/qupath-users) now exists)
* Add sample QuPath extensions, e.g.
  * QuPath-MATLAB integration
  * Prototype RNAscope analysis

### End of October 2016

* First 'official' QuPath release (same version as used for submitted research paper)

### November 2016

* Improved user documentation, with more tutorials & screencasts
* Developer documentation & API stabilization

### December 2016

* Presentation at [Global Engage Digital Pathology Congress](http://www.globalengage.co.uk/digital-pathology.html) in London (1 December)


----

## A note on version numbers

There is an argument to be made that starting off with ```v0.0.1-beta (pre-release)``` was a somewhat overly-conservative way to version software that has been in use at Queen's University for over a year, and in development for longer.

That's probably fair.  I ditched the ```beta``` quickly.

Nevertheless, the rationale behind the overall numbering scheme is based on [Semantic Versioning](http://semver.org), which describes:

> Given a version number MAJOR.MINOR.PATCH, increment the:

> * MAJOR version when you make incompatible API changes,
* MINOR version when you add functionality in a backwards-compatible manner, and
* PATCH version when you make backwards-compatible bug fixes.

This approach had been adopted by many projects, and has also been chosen here both because it seems eminently sensible, and also because it works well with [Maven](http://maven.apache.org).

It is planned to match the first 'published' version of QuPath to ```v0.1.0``` (although since 'published' here means 'in an academic journal', it is rather subject to whether the paper is accepted or not).  Until then, 'pre-release' versions will be released rapidly to iron out early bugs (and likely add some features), with numbers of the form ```v0.0.x```.

From that point on, small changes will see the PATCH version increase while everything else stays the same.  Users shouldn't see very much difference between these versions, and nor should they expect to see analysis results run with different PATCH versions to be different (although unfortunately no absolute promise can be made in this regard... since no one developing QuPath can know how your analysis is done, or guarantee they won't make a mistake).

Larger changes, possibly adding new features, will see the MINOR version number increase.  This should be more noticeable to a user... but still not a radical overhaul.

For both PATCH and MINOR version changes, it is always important to check the **Changelog** associated with each new version to see if you are likely to be affected by any changes, and to check that everything is performing as it should.  Sometimes a change may be made under the assumption that it won't affect anyone... but maybe it does affect you.  But since I recognize how annoying this would be, such changes should be rare - and I will attempt to avoid them.

MAJOR version changes are reserved for when QuPath changes substantially, or there is some improvement so massive that it needs more attention.  This shouldn't happen much.

### So when will v1.0.0 be released?

Hopefully one day.  However, given how momentous such an occasion would be, it is reserved for the day whenever QuPath's internals are considered suitably finalised that developers can count on (at least the most public parts of) them not changing.  Doing so requires knowing how QuPath will be used, and what 'developers' may want to do with it... which is something that is hard to predict, and can only be revealed in time.

### So can I use QuPath now, or should I wait?

The summary of this is that, even with its currently-ridiculously-low version number, QuPath should already be stable enough for general use.  If we were to wait until it was finalized with all planned features (and no bugs) then it would never be available.

From a user's point of view, v0.1.0 should be considered the first 'official' (i.e. not pre-release) version.  But even before then, QuPath can certainly be used profitably.  And any bugs shouldn't be there - so please do report any that you find.

The situation is slightly different for developers who want to dig into the bowels of QuPath's API to call whatever functions they find there.  These people should be prepared for some changes over the next months.  Such changes will generally be indicated in the Changelog, and always be findable through Git, and can always be discussed on the user forum or elsewhere.

But the great thing about open source is that it's possible for everyone to see what changes are being made - and through open discussion and participation, to be able to engage with and influence them.