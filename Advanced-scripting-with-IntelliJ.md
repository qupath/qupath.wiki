For serious scripting, QuPath's own *Script Editor* isn't ideal, due to its lack of advanced IDE features.

[IntelliJ IDEA](https://www.jetbrains.com/idea/), on the other hand, has excellent support for [Groovy](http://groovy-lang.org) (QuPath's preferred scripting language) - and can quite easily be set up to work nicely with QuPath.  This gives autocompletion and a whole load of other valuable features that makes scripting QuPath a lot more enjoyable and effective.


## Setting up IntelliJ IDEA with QuPath

### Prerequisites
First, you will need to install the following on your computer:

* QuPath
* A Java JDK, for at least Java 8 - see http://www.oracle.com/technetwork/java/javase/downloads/index.html
* Groovy - see http://groovy-lang.org (here, I installed on OS X with [Homebrew](http://brew.sh))
* IntelliJ IDEA - https://www.jetbrains.com/idea/ (here, I'm using the free, [Community Edition](https://www.jetbrains.com/idea/features/editions_comparison_matrix.html))


### Create a new Groovy project

* When you start up IntelliJ, select the option *Create New Project*.

<center>
![IntelliJ and QUPath](images/intellij_startup.jpg)<p>
</center>

* In the next dialog, select *Groovy* from the left menu in the *New Project* dialog.

* Also, setup the *Project SDK* by clicking *New...* - IntelliJ will likely find the path to the JDK you installed, or if not then point it in the right direction.

* Similarly, set up the *Groovy library* by clicking *Create...* and find the installation location of Groovy.

<center>
![IntelliJ and QUPath](images/intellij_project_groovy.jpg)<p>
</center>

### Setup project with QuPath

* You should now have an empty project, which looks something like that shown below.

<center>
![IntelliJ and QUPath](images/intellij_project_empty.jpg)
<p>
</center>

* Go to *File &rarr; Project Structure...* and select *Modules* on the left menu and the *Dependencies* tab in the center

![IntelliJ and QUPath](images/intellij_dependencies.jpg)<p>

* Click the *+* symbol in the bottom left, and locate your QuPath installation.  Somewhere inside, you should find a *qupath* subdirectory containing files ending with *.jar*.  Select this and press *OK*.

![IntelliJ and QUPath](images/intellij_dependencies_select.jpg)

* Optionally do the same with the *jars* subdirectory in your QuPath installation, if you want access to some of QuPath's existing third-party dependencies.

![IntelliJ and QUPath](images/intellij_dependencies_complete.jpg)<p>


### Add QuPath source code (optional)

* Before closing the window from the previous step, double-click on the imported *qupath* directory.  In the small window that appears, click on the *+* symbol on the bottom left to attach another directory.

![IntelliJ and QUPath](images/intellij_attaching_sources.jpg)<p>

* Find the *sources* subdirectory inside the *qupath* directory, and add this.  This will give IntelliJ access to the QuPath source code, which can be a huge help when figuring out how QuPath works and writing scripts.

![IntelliJ and QUPath](images/intellij_sources.jpg)<p>

> By clicking on a method while holding down the *Ctrl* (or *Cmd*) key, IntelliJ will open up the source code for that method - if available.



### Create a new script

* Returning to your empty project, choose *File &rarr; New &rarr; Groovy script*.

<center>
![IntelliJ and QUPath](images/intellij_new_script.jpg)<p>
</center>

* Start typing your script... you can kick it off by entering

```java
import qupath.lib.scripting.QP

imageData = QP.
```

* After typing the 'dot' after *QP.* press *Ctrl + space* to see QuPath's autocomplete in action - which is considerably more extensive and helpful than that included in QuPath's own script editor.

> Note: ```java qupath.lib.scripting.QP``` is a Java class that contains various static methods that can be useful during scripting, described [here](Writing-custom-scripts#static-methods-in-qp--qpex).  ```java qupath.lib.scripting.QPEx``` could also be used instead, since it contains everything in ```QP``` plus a bit more (the 'ex' stands for 'extended').

> Since all the methods in both ```QP``` and ```QPEx``` are imported in QuPath by default, you don't actually need to type them to get the script to run.  So in other words the following three lines all do the same:
```java
detections = QP.getDetectionObjects()
detections = QPEx.getDetectionObjects()
detections = getDetectionObjects()
```
> However you do need to type them if you want IntelliJ to help with autocomplete suggestions.


<center>
![IntelliJ and QUPath](images/intellij_autocomplete.jpg)
<p>
</center>

* Continue entering a script.  Here's a possibility below:

```java
import qupath.lib.scripting.QP

imageData = QP.getCurrentImageData();

if (imageData == null) {
    print("No image open!");
    return
}

print("Current image name: " + imageData.getServer().getShortServerName());

hierarchy = imageData.getHierarchy();
print("Current hierarchy contains " + hierarchy.nObjects() + " objects");
```

<center>
![IntelliJ and QUPath](images/intellij_script.jpg)<p>
</center>


### Run your script through QuPath

* Start QuPath and open your script there, either by
    * Dragging the *.groovy* file you've written onto the QuPath window, or
    * Using *Automate &rarr; Shared scripts... &rarr; Set script directory...* within QuPath to set the primary directory containing scripts, and then select it from the resulting menu inside *Automate &rarr; Scripts... &rarr;*

* Run your script in QuPath using *Run &rarr; Run*

> Note: Within QuPath's *Script Editor*, if the option *File &rarr; Auto refresh files* is selected, then QuPath will automatically update your script whenever you make and save changes to it in IntelliJ.  This means you can happily work in IntelliJ, writing and editing your script, and then return to QuPath when necessary to run it.

<center>
![IntelliJ and QUPath](images/intellij_qupath.jpg)
<p>
</center>