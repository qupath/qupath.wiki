## Find commands quickly

Pressing ```Ctrl + L``` (or ```Cmd + L``` on a Mac) brings up the *Command List*.  This is a much more effective way to find commands than searching through the menus.  It is described under [[Getting help]].

## Fast navigation

#### Multi-touch gestures

If you have a trackpad or touch-sensitive mouse, experiment with the options under *Tools &rarr; Multi-touch gestures*.  My preference is to turn on *Use scroll gestures* only.  This means the swipes and scroll gestures no longer zoom in or out unless the *Shift* key is held down; if it is not, then they result in fast navigation across the slide.


#### Navigating with shortcut keys

Whenever the viewer is in focus, the arrow keys can also be used to navigate around the slide.  If *Shift* is held down, the *up* and *down* arrow keys can also be used to zoom in and out.

For a **TMA** slide that has been dearrayed, the arrow keys switch to moving around the slide one core at a time - selecting and centering each core.


## Fast annotations

#### Use shortcut keys

It's essential to become familiar with the shortcut keys to annotate an image quickly.  All of the main drawing tools have shortcuts, which can be seen in the *Tools* menu.  Many of them are simply the first letter of the tool, i.e. ```r``` for *rectangle*, ```p``` for *polygon*, ```b``` for *brush*.  ```m``` for *move* is particularly important.


#### Zoom in & out while using the *Brush* tool

By default, the width of the *Brush* tool depends upon the magnification at which the image is being viewed.  This can be changed in the **Preferences** <img src="images/icons/Cog.png" width="25px"/>, but it is probably best leave it as it is - because allowing the *Brush* tool to be zoom-dependent means that it is often the only tool you need when annotating many regions across an image.  Not only can it be used to draw arbitrarily complex shapes, but pressing the *Alt* key while drawing with the *Brush* can also be used to *remove* regions from an annotation as well.

When this is combined with [multi-touch gestures](#multi-touch-gestures) it becomes even more effective.


#### Use the *Wand* tool for areas of high contrast

The *Wand* tools <img src="images/icons/Wand.png" width="25px"/> is most useful for annotating areas that contrast highly with their surroundings.  For example, areas of strong positive staining surrounded by negative staining can be selected extremely quickly with judicious use of the *Wand*.  So too can areas of tissue surrounded by background, or even individual nuclei.  The key is to keep in mind at the *Wand* tool is (by default) zoom-dependent - just like the *Brush* tool.  Therefore before using it, you should zoom to a magnification where the area you want to draw around is fairly homogenous, and clearly distinct from the surroundings.


### Annotating tiles

When identifying regions based on classifying tiles, consider switching on the **Tile brush** option in the **Preferences** <img src="images/icons/Cog.png" width="25px"/>.  Whenever you click on a tile, this will then result in a ROI being created that exactly covers the tile - rather than simple a circle.  As you hold down the mouse and drag across the image, more tiles are added to the annotation as required.


## Classifying quickly

#### Setting annotation classes

Remember there are [various ways to set annotation classifications](Object-classifications#classifying-annotations) - the quickest being to hold down shift while right-clicking on a new annotation to bring up the 'circle menu'.

![Set class of annotation by shift + right-click](images/classify_annotation_circle_menu_small.jpg)

