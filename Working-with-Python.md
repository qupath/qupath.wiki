[Python](https://www.python.org) is an extremely popular programming language, for both full applications and quick scripts.  With the help of the [Scipy stack](https://www.scipy.org/), and various deep learning libraries, it is also becoming increasingly popular for scientific programming and image classification.


## Scripting with Jython
The easiest way to use Python with QuPath is through [Jython](http://www.jython.org).  This an implementation of Python for the Java Virtual Machine.  What this means in practice is that it lacks support for extensions written for the version of Python written in C, i.e. 'CPython'.  Unfortunately, these extensions include very useful things like Numpy and Scipy.  You can't use these with QuPath via Jython.

Consequently, Jython is of somewhat limited use in terms of linking QuPath with the outside world.  Still, it provides good scripting and file handling functionality for anyone already familiar with Python.

To get started with Jython, it may already be available under *Automate &rarr; Show script editor*, and then change the language to *Jython* under the *Language &rarr;* menu.

If Jython isn't available, you can install it simply be downloading *Jython-standalone.jar* from the [Jython downloads page](http://www.jython.org/downloads.html) and drag it onto QuPath while it is running.  The next time QuPath is restarted and the script editor is opened, the Jython menu option should appear.


## QuPath and CPython
There are several options for connecting a Java application (such as QuPath) and a full CPython installation, to enable the best of both worlds.

At this point, none of these solutions have been fully developed for QuPath/CPython integration, but below there are some suggestions regarding how to get started.  If anyone has a better solution, or has time to work on more complete integration, please do get in touch on the **forum** to share your method.


### Py4J - A Bridge between Python and Java

As the [Py4J website](https://www.py4j.org) states,

> Py4J enables Python programs running in a Python interpreter to dynamically access Java objects in a Java Virtual Machine. Methods are called as if the Java objects resided in the Python interpreter and Java collections can be accessed through standard Python collection methods. Py4J also enables Java programs to call back Python objects.

To get started, you will need to follow the Py4J [download instructions](https://www.py4j.org/install.html).  Then ensure the py4j-0.x.jar file can be seen by QuPath - if it isn't already there, drag this onto QuPath to install it as an extension.

Then you can run the following script within QuPath (once!) to start the GatewayServer used to communicate between Python and Java:
```java
import py4j.GatewayServer;
import qupath.lib.gui.QuPathGUI;

QuPathGUI qupath = QuPathGUI.getInstance();
GatewayServer gatewayServer = new GatewayServer(qupath);
gatewayServer.start();
print('GatewayServer address: ' + gatewayServer.getAddress())
```

After doing this, you can go into Python and being interacting with QuPath as follows:
```python
from py4j.java_gateway import JavaGateway
gateway = JavaGateway()
qupath = gateway.entry_point
image_data = qupath.getImageData()
path = image_data.getServer().getPath()
print('Current image path: ' + path)
n_objects = image_data.getHierarchy().nObjects()
print('Current hierarchy contains %d objects' %  n_objects)
```

(Note from Pete: This works nicely for me, except that I ran into major performance issues when trying to pass an image or anything reasonably large... I'd be happy if anyone has a better way, or can show something I did wrong...)


### JEP - Java Embedded Python
[JEP](https://github.com/mrj0/jep) provides an alternative for accessing CPython.  It is apparently [not 100% reliable with all CPython extensions](https://github.com/mrj0/jep/wiki/Workarounds-for-CPython-Extensions) - but performance can be very good.  Conceivably, it might be used for applications such as cell segmentation using image processing operations coded in Python.

Set up is not entirely straightforward, since it's necessary to ensure that the required native libraries are found by Java.  One way is to run QuPath directly through an IDE (e.g. Eclipse).  Another is to install JEP as normal, and then copy some files to some more easy-to-find places.

For example, I have previously set up JEP on OS X by:

* Creating a symbolic link in my *QuPath extensions directory*
* Copying the native libraries into my main QuPath installation, alongside the other native libraries that are already there (likely inside a directory called *Java* - various native libraries from OpenCV and OpenSlide are already there).

Assuming the paths have been set appropriately, the following Groovy script can then be used to get started.  It takes a thumbnail from an open image, then calculates the mean value for each RGB channel - first using Java, then secondly using Python.

```Java
import jep.Jep
import jep.JepConfig
import jep.NDArray
import qupath.lib.analysis.stats.StatisticsHelper
import qupath.lib.gui.QuPathGUI
import qupath.lib.scripting.QPEx

import java.awt.image.BufferedImage

/**
 * Demonstration of using QuPath with JEP + Numpy.
 * 
 * Created by pete on 11/09/2016.
 */

// Get an RGB thumbnail from the current image
BufferedImage img = QPEx.getCurrentImageData().getServer().getBufferedThumbnail(200, -1, 0);

// Extract pixels for each channel as float arrays
int w = img.getWidth();
int h = img.getHeight();
float[] red = img.getData().getSamples(0, 0, w, h, 0, (float[])null);
float[] green = img.getData().getSamples(0, 0, w, h, 1, (float[])null);
float[] blue = img.getData().getSamples(0, 0, w, h, 2, (float[])null);

// Print mean values for each channel from Java
println("Mean red (from Java): " + StatisticsHelper.computeRunningStatistics(red).getMean());
println("Mean green (from Java): " + StatisticsHelper.computeRunningStatistics(green).getMean());
println("Mean blue (from Java): " + StatisticsHelper.computeRunningStatistics(blue).getMean());

// Create JEP instance
Jep jep = null;
try {
   jep = new Jep(new JepConfig()
            .setInteractive(false)
            .setClassLoader(QuPathGUI.getClassLoader()));
} catch (Throwable t) {
    // This is clumsy, but will show if there is library-locating trouble
    println(t)
    t.printStackTrace();
    return;
}
print("Started JEP: " + jep.toString())

// Send float arrays to JEP
NDArray<float[]> nd = new NDArray<>(red, h, w);
jep.set("r", nd);
nd = new NDArray<>(green, h, w);
jep.set("g", nd);
nd = new NDArray<>(blue, h, w);
jep.set("b", nd);

// Print mean values for each channel using JEP + Numpy
// Note!  This won't appear in QuPath's log window, since the printing goes to the 'wrong' place...
String script = """
print('Mean red value: ' + str(r.mean()))
print('Mean green value: ' + str(g.mean()))
print('Mean blue value: ' + str(b.mean()))
"""

// Move through script, line by line
// See https://github.com/mrj0/jep/issues/55
// Also, consider jep.runScript(String path) instead
for (String s : script.split("\n")) {
    // Skip empty lines (they might interfere with blocks?)
    if (s.trim().isEmpty())
        continue;
    // Evaluate the line
    jep.eval(s)
}

// Print the same results using a different approach
// Here, we request only the results from JEP, then print in a 'standard' Groovy way
println("Mean red from Python: " + jep.getValue("r.mean()"))
println("Mean green from Python: " + jep.getValue("g.mean()"))
println("Mean blue from Python: " + jep.getValue("b.mean()"))

// Flush & finish
jep.eval(null)

// I really should close this... however, when doing so it can throw an exception if run more than once
// It appears that running the first time without closing is somehow 'helpful'
// jep.close();
```


### Alternatives
An interesting (but untested) alternative is [JavaBridge](https://pypi.python.org/pypi/javabridge)