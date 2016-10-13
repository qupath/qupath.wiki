**MATLAB extension containing required scripts coming soon - the following instructions will make more sense when it is available...**

There are two main approaches to use QuPath and MATLAB together interactively, each with pros and cons:

1. **Launch QuPath from within MATLAB**
    * **Advantages:** Full access to QuPath's Java classes from within MATLAB; possible to run commands from MATLAB's *Command Window* rather than QuPath's (rather more limited) *Script Editor*
    * **Disadvantages:** Setup can be awkward; differences in required native libraries can cause conflicts (e.g. the version of *libtiff* used with OpenSlide and MATLAB are incompatible)
2. **Control MATLAB from inside QuPath (> MATLAB R2016b only)**
    * **Advantages:** Clean separation between QuPath and MATLAB - both can be run as normal, and data sent from QuPath to MATLAB and variables pulled back; Groovy scripting can make this fast and interactive.
    * **Disadvantages:** Not possible to control QuPath from within MATLAB, so necessary to switch back and forth between applications.  No direct access to Java classes from within MATLAB - need to convert on the QuPath side before sending.

This section explains how to get started with both methods, and describes some of the tools already available to help.

> Here we focus on interactive use of QuPath and MATLAB together.  The [MATLAB Compiler SDK](http://uk.mathworks.com/help/compiler_sdk/gs/create-a-net-application-with-matlab-code.html) offers another way (untested with QuPath!) to combine MATLAB and Java code.


## Getting started

To begin:

* Download and install the [**QuPath MATLAB extension**](https://github.com/qupath/qupath-matlab-extension).
* From within QuPath, run *Extensions &rarr; MATLAB &rarr; Export MATLAB scripts* and select a directory into which the MATLAB ```.m``` files should be exported


## Launch QuPath from within MATLAB

This section describes how to launch QuPath from inside MATLAB, effectively using QuPath as a whole slide viewer for MATLAB.

### Run the MATLAB-QuPath setup script from within MATLAB
First, MATLAB needs to set the Java classpath so that it knows where all QuPath's requirements lie.

This can be done by opening a MATLAB command prompt, navigating to the location of the scripts downloaded previously, and running the following:
```matlab
setup_qupath
```

This will prompt you to identify the path to where QuPath is installed, and set the (static) Java classpath within MATLAB accordingly.


### Set MATLAB to use Java 8

When running the setup script, you may have seen a warning about the Java version used by MATLAB.  This is because MATLAB (currently) uses an older version of Java than QuPath requires by default.

You can confirm the version of Java used within MATLAB by running the following command at the command prompt:
```matlab
version -java
```
QuPath requires Java 8 (often written as Java 1.8.*something*).  If MATLAB is using anything earlier than this, then it won't work with QuPath.

The fix is reasonable straightforward, but requires two steps:

#### 1 - Install Java 8
If you don't already have it, Java 8 can be downloaded from [www.oracle.com](http://www.oracle.com/technetwork/java/javase/downloads/index.html); I use the Java Development Kit (JDK).

#### 2 - Create a new MATLAB launcher
MATLAB needs to be started up in a different way to make sure that it uses the newer Java version.  The easiest way to do this is to create a new launcher (shortcut) to click on to open MATLAB.  This can be created by following the instructions for the appropriate operating system below:

* [Windows](http://uk.mathworks.com/matlabcentral/answers/130359-how-do-i-change-the-java-virtual-machine-jvm-that-matlab-is-using-on-windows)
* [macOS](http://uk.mathworks.com/matlabcentral/answers/103056-how-do-i-change-the-java-virtual-machine-jvm-that-matlab-is-using-for-mac-os)
* [Linux](http://uk.mathworks.com/matlabcentral/answers/130360-how-do-i-change-the-java-virtual-machine-jvm-that-matlab-is-using-for-linux-os)

> Note that each link above also includes a script that can be run from MATLAB to automate the process.


### Update the Java memory settings within MATLAB

When using QuPath from within MATLAB, you will almost certainly want to have more memory available for Java than MATLAB's defaults.  To ensure this, you should increase the [Java Heap Memory Preferences](http://uk.mathworks.com/help/matlab/matlab_external/java-heap-memory-preferences.html) in MATLAB.


### Restart MATLAB and launch QuPath

Having performed all the above steps, you will need to restart MATLAB - **using the new launcher created above!** -  for them to take effect.

Then you can start QuPath using the helper method downloaded above:
```matlab
qupath = QuPath.getInstance()
```

This should lead to an instance of QuPath being started up from inside MATLAB.


### Try a demo script

Open an image within QuPath, and try to control it from within MATLAB using the ```qupath``` object.

Two demo scripts are provided in the directory that you downloaded to show what is involved: ```qupath_superpixels_script.m``` and ```qupath_tma_script.m```.

Both require an image to be opened.  The second script also requires a TMA images, which has been dearrayed within QuPath.

> Warning!  There may be some native library issues setting up MATLAB and OpenSlide, which prevents using OpenSlide for whole slide image reading with MATLAB.  Stay tuned for a workaround coming soon...


## Control MATLAB from inside QuPath
Starting with **2016b**, MATLAB comes with a [MATLAB Engine API for Java](https://uk.mathworks.com/help/matlab/matlab-engine-api-for-java.html).  This makes it possible to send variables from within QuPath to a running MATLAB session, manipulate them within MATLAB if necessary, and pull back the results if required.


### Update QuPath configuration


### Set path to MATLAB engine


### Start a shared MATLAB session

Start up a MATLAB session, and run the following command at the command prompt:

```matlab
matlab.engine.shareEngine
```


### Create Groovy scripts to exchange data
