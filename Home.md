#Warren's Blog#

----------

##Suppressing Java FindBugs Warnings##

*12/17/2014 10:47:35 AM*

Sometimes, static code analyzers will find and report issues that are false positives, or may not be relevant.  For example, the following code was creating a Findbug warning:

`if (car.getMake() instanceof CarManufacturer){`

There is really nothing wrong with this code, but FindBugs was creating the following report:

> **BC: instanceof will always return true for all nonnull values in com.jalamor.cars.service.helper.CarHelper.getCarMake(car), since all com.jalamor.cars.service.helper.CarHelper are instances of com.jalamor.cars.service.helper.CarHelper**

> *This instanceof test will always return true (unless the value being tested is null). Although this is safe, make sure it isn't an indication of some misunderstanding or some other logic error. If you really want to test the value for being null, perhaps it would be clearer to do better to do a null test rather than an instanceof test.*

To silence this warning (and other like it):

1. Get the [FindBugs.zip](http://sourceforge.net/projects/findbugs/files/) and unzip it to a temp folder.
2. Find the `annotations.jar` and `jsr305.jar` and copy them to your project lib folder (wherever you put JARs in your project).

3. Add them to your classpath. e.g.

	`<classpathentry kind="lib" path="lib/annotations.jar"/>`

	`<classpathentry kind="lib" path="lib/jsr305.jar"/>`

4. Annotate the method that contains the FindBug (note it's type value is 'BC') warning you want to ignore. e.g. To ignore the warning on the code mentioned above we could add the following annotation above the method signature:

	`@SuppressFBWarnings(value = "BC", justification = "because we know better")`

5. The import for the `@SuppressFBWarnings` class is `import edu.umd.cs.findbugs.annotations.SuppressFBWarnings;`

----------

##Eclipse Will Not Start Up##

*1/8/2015 9:04:01 AM*

When starting eclipse (RAD) I got a message box pop up that stated that eclipse could not be started and to look at log file `C:\projects\MyProject\.metadata\.log`

The error message I noticed at start up in the log was: 

    !MESSAGE An error occurred while automatically activating bundle org.eclipse.core.resources (1063).
    !STACK 0
    org.osgi.framework.BundleException: Exception in org.eclipse.core.resources.ResourcesPlugin.start() of bundle org.eclipse.core.resources.

The message gives a big clue to the problem by telling us the package, and a quick google search revealed that the problem area was the folder `C:\projects\MyProject\.metadata\.plugins\org.eclipse.core.resources`

To get it working, I right clicked on the folder, selected ***properties***, selected the ***Previous Versions*** tab, then selected the folder backup from yesterday (most recent that worked), then hit the ***Restore...*** button.  This pops up a dialog asking `"Are you sure you want to do this, it cannot be undone"`, hit ***Restore*** button and wait for it to finish.  

RAD can now start up again.

----------

