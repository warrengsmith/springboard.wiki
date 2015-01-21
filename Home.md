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

##Using GIT to Merge Code from One Branch to Another##

1/13/2015 2:27:05 PM 

This technique can be used to merge code from any branch to another branch.  In this case we are merging master branch into develop branch for MyProject project using Git Bash.

Start by finding the path to the project using eclipse.  Right click on the project in the Java package explorer and choose Properties, then look at the location.

**Start GIT Bash** - You should see something like this:

    Welcome to Git (version 1.8.0-preview20121022)
    
    Run 'git help git' to display the help index.
    Run 'git help <command>' to display help for specific commands.
    
    wsmith@jalamor /c/projects/EGit_Repositories

On my machine it opened in `/c/projects/EGit_Repositories`, so all I had to do was enter the command 

	$ cd MyProject

which resulted in

    kahwgs@KAHJAX77917 /c/projects/EGit_Repositories/MyProject (develop)

**Change branch** - I am in the *develop* branch. You want to be on the branch you are merging into.  If you are on the wrong branch, you can switch using the checkout command

	$ git checkout origin/develop

or 

	$ git checkout origin/master


**Check Status** - Next check that everything is clean and nothing is staged by entering command `git status`.  You should get something like:
    
    $ git status
    #On branch develop
    nothing to commit, working directory clean

**Merge Tool Configuration** - Ensure that you have beyond compare set up for doing code merges:

    $ git config --list
    core.symlinks=false
    core.autocrlf=false
    color.diff=auto
    color.status=auto
    color.branch=auto
    color.interactive=true
    pack.packsizelimit=2g
    help.format=html
    http.sslcainfo=/bin/curl-ca-bundle.crt
    sendemail.smtpserver=/bin/msmtp.exe
    diff.astextplain.textconv=astextplain
    rebase.autosquash=true
    user.name=warren.smith
    user.email=wsmith@jalamor.com
    diff.tool=bc3
    **difftool.bc3.path=C:\Program Files (x86)\Beyond Compare 3\BCompare.exe**
    difftool.prompt=false
    merge.tool=bc3
    **mergetool.bc3.path=C:\Program Files (x86)\Beyond Compare 3\BCompare.exe**
    mergetool.prompt=false
    mergetool.keepbackup=false
    core.repositoryformatversion=0
    core.filemode=false
    core.logallrefupdates=true
    remote.origin.url=ssh://git@stash.jalamor.com:7999/paym/MyProject.git
    remote.origin.fetch=+refs/heads/*:refs/remotes/origin/*
    remote.origin.fetch=refs/tags/*:refs/tags/*
    remote.origin.push=refs/heads/master:refs/heads/master
    remote.origin.push=refs/tags/*:refs/tags/*
    remote.origin.push=refs/heads/develop:refs/heads/develop
    branch.master.remote=origin
    branch.master.merge=refs/heads/master
    branch.develop.merge=refs/heads/develop
    branch.develop.remote=origin

**Merging** - Use the `git merge master` command to tell Git to merge the master branch into the develop branch. This will auto-merge whatever it can, but there may be some conflicts which require intervention.

**Merge Tool** -When there are conflicts, use command `git mergetool`.  This will open up Beyond Compare (assuming you have it configured correctly) with 4 windows:


1. The top left window is the branch you are merging into (in this case develop)
2. The top right window is the branch you are merging from (in this case master)
3. The top middle window is the base version (prior to changes in develop or master).
4. The bottom window version is the merged version that you are creating.  Make the bottom version look like it needs to, then save the merged file.

If there are multiple files that have conflicts, the next file will open in Beyond Compare until they are all taken care of.  If you cannot yet determine how the file should be, you can simply close Beyond Compare and it will take you to the next conflict (if there is one).  Be aware that if you do this, you are in a state of limbo until you get the conflict fixed and a commit pushed.


**Git push** - When you have your commit ready to be pushed, use the command `git push origin/develop` or simply go back into your IDE and use the GIT Plugin (which I reccommend).

----------

##JUnit Tests with Temporary Files

1/21/2015 3:38:34 PM 

Sometimes when attempting to write JUnit tests for classes that use files, it's easier to use a real file rather than mocking.  This can be troublesome in itself if you are pushing the code base to an automated build server that does not have the same drives and folder structure as your local machine on which you are writing the tests.  This is where JUnit TemporaryFolder Rule can help.  Simply add the **TemporaryFolder** and **@Rule** annotation to your test class, then use it. At the end of each JUnit test, the folders and files you created will be deleted.  Here's an JUnit/JMockit/Hamcrest example that creates a test file call **myFile.txt**, then adds a couple of lines to it, then removes lines from it:

	@Rule
	public TemporaryFolder folder = new TemporaryFolder();

	@Test
	public void testRemoveLastLineOfFile() throws ProcessingException, IOException {
		final File createdFile = folder.newFile("myFile.txt");
		FileHelper.appendStringToFile(createdFile, "line 1.\r\n");
		FileHelper.appendStringToFile(createdFile, "line 2.\r\n");
		assertThat(FileHelper.readNumberOfLinesInFile(createdFile), is(equalTo(2)));
		FileHelper.removeLastLineOfFile(createdFile);
		assertThat(FileHelper.readNumberOfLinesInFile(createdFile), is(equalTo(1)));
		FileHelper.removeLastLineOfFile(createdFile);
		assertThat(FileHelper.readNumberOfLinesInFile(createdFile), is(equalTo(0)));
		int intLength = (int) createdFile.length();
		assertThat(intLength, is(equalTo(0)));
	} 

----------


