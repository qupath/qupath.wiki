Projects provide a means to:

* Group together related images
* Easily switch between images (by clicking on thumbnails in the project image list)
* Organize your *.qpdata* files, along with scripts, classifiers and other useful things
* View a larger thumbnail and some file data by hovering the mouse over an image, without needing to open it fully

For any serious studies using QuPath where you need to work with more than one image, you will almost certainly want to make a project.

#### Project image list within QuPath
![Importing images to project](images/project_images.jpg)


## Creating a project
To create a project, choose *File &rarr; Project... &rarr; Create new project*.  You will then have to select a folder in which the project will be made.

> **Warning!**  The new project folder must be empty. QuPath will assume it's allowed to do whatever you like within the folder you give it - which may include overwriting files.  For this reason, it's best to leave the management of that folder entirely up to QuPath and to avoid adding, removing or renaming files manually within it (at least unless you've read the [[Project structure]] section thoroughly).

## Adding single images to a project
Once a project has been created and opened, any time you open another image you will be asked whether you want to add it to the project.  If so, it will appear in the list shown on the *Project* tab of the left-hand panel, along with a thumbnail image.

## Adding multiple images to a project
One of the main benefits of projects is that they help with managing large numbers of images.  Adding them one-by-one to a project would be rather time-consuming.

A better option is *File &rarr; Project... &rarr; Import images to project*.  Here, you can manually select multiple files from a file chooser, or else copy and paste lists of file paths or URLs.  For the latter, the paths should be represented as plain text, with each path on a new line.

#### Import images to a project
![Importing images to project](images/project_import.jpg)

## Removing images from projects
Select the image you want to remove in the *Project* tab's image list, and right-click to see the option to remove it.


## Sorting images
There is currently a (rather rudimentary) sorting facility for the *Project* tab's image list, again accessed by right-clicking.  If you are fortunate, this will allow you to sort images by biomarker.  However if you are unfortunate, the sorting will not be very meaningful.  It is parsed automatically from the file paths, and isn't guaranteed to be correct.

It isn't yet possible to correct any errors here from within QuPath's main user interface, although this is planned for a future release.


## The future of projects
For now, QuPath's projects are rather simple.  At some point it's planned to make them rather more sophisticated, and able to represent more complicated relationships between images or to store additional data... but not everything is there yet.

> If you would like more of the technical details about projects as they currently are - which can help overcome some of their limitations - see the [[Project structure]] section.