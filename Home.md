#Warren's Blog#

----------

##Suppressing Java FindBugs Warnings##

*12/17/2014 10:47:35 AM*

Sometimes, static code analyzers will find and report issues that are false positives, or may not be relevant.  For example, the following code was creating a Findbug warning:

`if (polInfo.getPersAutoPolicy() instanceof PersAutoPolicyType){`

There is really nothing wrong with this code in the Payment Service Batch code base, but FindBugs was creating the following report:

> **BC: instanceof will always return true for all nonnull values in com.usg.billing.batch.service.helper.PolicyInquiryServiceHelper.getBillingSystem(PolInfoType), since all com.unitrin.acord1110.policy10.xml.PersAutoPolicyType are instances of com.unitrin.acord1110.policy10.xml.PersAutoPolicyType**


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
