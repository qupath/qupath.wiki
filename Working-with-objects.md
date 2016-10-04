The previous sections described the nature of objects, why they exist, and how to use them.

This section ends with some practical tips for working with objects.


## Customizing object display
It's possible to independently change whether TMA cores, annotations or detections are displayed, and also to independently switch whether annotations or detections are shown as outlines or filled.  In terms of display, tiles more or less follow detections (since they are special examples of detections) and use the same commands to control them, since you generally only have one or the other.  The same is true of cells, except that there are options available to change whether cells are viewed with/without nuclei, or as nuclei only.

#### Changing how objects are displayed
![Changing how objects are displayed](images/types_displaying.jpg)

The display of objects can be changed in multiple ways.  Some (e.g. to adjust cell display) are accessible by right-clicking on the image or within the *View* menu.  However, the most common adjustments are accessible using shortcut keys:

* <img src="images/icons/Annotations.png" width="25px"/> **Show and hide annotations** - shortcut **A**
* <img src="images/icons/TMA_grid.png" width="25px"/> **Show and hide a TMA grid** - shortcut **G**
* <img src="images/icons/Detections.png" width="25px"/> **Show and hide detections** - shortcut **H** (for 'hide')
* <img src="images/icons/Detections_fill.png" width="25px"/> **Fill and unfill detections** - shortcut **F**



## Editing & locking objects

Once created, detections can't be edited.  Annotations and TMA cores can *usually* be edited, for example by moving or resizing them.  However, this isn't always the case, because sometimes editing an existing annotation or TMA core accidentally could confuse things.  The main example is if detections are made within a TMA core or annotation, then we normally want the parent to remain fixed in place from that point on - and not shifted arbitrarily to no longer coincide with the detection it contains.  For this reason, TMA cores and annotations can sometimes be locked.  Locking almost always takes care of itself without you needing to worry about it, but if you want more control then right-clicking on an annotation gives an option to lock or unlock it.

![Unlocked annotation](images/annotation_unlocked.jpg)

*The annotation on the left is selected and unlocked.  You can tell because the little squares are 'handles' useful for resizing.*

![Locked annotation](images/annotation_locked.jpg)

*The annotation on the right is selected and locked.  Note: no little resizing handles. It was locked because it was used as the ROI when creating the detections inside.*

![Unlocking an annotation](images/annotation_being_unlocked.jpg)

*Right-clicking on a locked annotation gives the option to unlock it...*

![Causing trouble by moving an unlocked annotation](images/annotation_unlocked_bad.jpg)

*...although you probably don't want to do this, since then moving the newly-unlocked annotation can be confusing.*
