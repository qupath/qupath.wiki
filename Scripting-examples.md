



## Showing a directory chooser
It took a long time for QuPath to have a proper *Preferences* panel <img src="images/icons/Cog.png" width="25px"/>.  Before then, the clumsy workaround was to copy and paste a script such as the following one into QuPath's script editor, then run it:

```java
import javafx.application.Platform
import qupath.lib.gui.QuPathGUI
import qupath.lib.gui.prefs.PathPrefs

// Set the ImageJ plugins path
String path = PathPrefs.getImageJPath();
File dir = path == null ? null : new File(path);
Platform.runLater({ ->
    dir = QuPathGUI.getDialogHelper().promptForDirectory(dir);
    if (dir != null)
        PathPrefs.setImageJPath(dir.getAbsolutePath());
});
```

This should open up a directory chooser to let you specify the the ImageJ plugins directory.

While this specific script should no longer be needed (because the setting can be adjusted in the *Preference panel* instead), it illustrates the use of
```java
Platform.runLater(Runnable r);
```
with Groovy.  Actually, it shows the use of a Groovy [Closure](http://groovy-lang.org/closures.html) in place of a Java [Lambda expression](https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html).

> GUI programming with scripts is currently rather awkward because of threading issues, and the need for all GUI interaction to be on the JavaFX Platform thread.  This should be improved in a later QuPath release...