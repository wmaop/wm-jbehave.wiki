Maven gives an easy way to manage package/project dependencies and provide a consistent way for developers to automatically set up projects within Eclipse.   This method below shows the steps to manually create a Maven project which is a one-off task per IS package.

Running JBehave tests results in the execution of a java class, finding the tests within a directory then exercising these tests against a running IS (Local by default but can be a server elsewhere).   There is no explicit need for the tests to be located within the IS package which they are being tested.  ﻿A test project therefore can be a stand alone Java project that only runs tests or the tests can be included into the IS package and the package Maven enabled.

* From within the Java Perspective in Designer, File -> New -> Maven Project
* To set up as an independent project, ie not related to an IS package:
  * Choose a location where the project resides and from which you can commit the project into source control.   Then click _Next_
* Alternatively, to set up IS package as a Maven project to include tests:
  * Choose the location where the IS package resides.  This may be local or a remote mount to the _packages_ directory
* Choose the _maven-archetype-quickstart_  and click Next
* Enter a group id related to your company domain and team, eg: _com.acme.inttech_
* Add an artifact id related to the IS package, eg: _ComAcmeBilling_
* Set the version to something.  Usual is something like _1.0.0-SNAPSHOT_
* Click Finish
* In the _Navigator_ or _Package Explorer_ view, locate the _pom.xml_ file, open it and select the _dependencies_ tab
* If the version of JUnit is showing as 3.8.1, ie, pre 4.0, click the junit line, click _Properties..._ and change the version to *4.12* then click OK.
* To add the JBehave runtime to the project, click _Add..._ for the Dependencies and enter
  * Group Id of *org.wmaop.jbehave*
  * Artifact Id of *wm-jbehave*
  * Version of *1.0.0* (Or whatever is the latest.  See the download page for latest versions)
  * Set the _scope_ to *test* and click OK
* If you click the pom.xml tab there should be the definition with the wm-jbehave and junit dependencies showing:
````
<dependencies>
    <dependency>
        <groupId>org.wmaop.jbehave</groupId>
        <artifactId>wm-jbehave</artifactId>
        <version>1.0.0</version>
        <scope>test</scope>
    </dependency>
    <dependency>
      <groupId>junit</groupId>
      <artifactId>junit</artifactId>
      <version>4.12</version>
      <scope>test</scope>
    </dependency>
</dependencies>
````

Within the _Navigator_ view:
* Create a _src/test/resources/data_ folder into which all your IData XML files should reside
* Create a _src/test/resources/stories_ folder where all you .story files should be created
* Add a log4j.properties file into _src/test/resources_ with default output:
````
# Root logger option
log4j.rootLogger=DEBUG, stdout
# Direct log messages to stdout
log4j.appender.stdout=org.apache.log4j.ConsoleAppender
log4j.appender.stdout.Target=System.out
log4j.appender.stdout.layout=org.apache.log4j.PatternLayout
log4j.appender.stdout.layout.ConversionPattern=%d{yyyy-MM-dd HH:mm:ss} %-5p %c{1}:%L - %m%n
````
* Create a Java class in src/test/java/test.    Call it **_TestRunner.java_** and put in the following content.   This is the file you will right-click and _Run As JUnit Test_ when you want to execute tests.
````
package test;
import org.junit.runner.RunWith;
import org.wmaop.bdd.jbehave.JBehaveRunner;
import de.codecentric.jbehave.junit.monitoring.JUnitReportingRunner;
 
@RunWith(JUnitReportingRunner.class)
public class TestRunner extends JBehaveRunner {}
````
* Create your first story.  Right click on _src/test/resources/stories_ and select _New_ -> _Other_ then choose _JBehave Story_ (Or type 'story' at the top)
![Create a new story](images/createNewStory.PNG)
* Paste in a sample to your story to test it: 
````
Verify pipeline interaction
 
Narrative:
In order to observe service state
As a test framework
I want to interact with the pipeline 
 
Scenario: Verify setting of pipeline values
Given pipeline values inString1 = "hello "; inString2 = "world"
When invoke pub.string:concat without idata
Then show pipeline in console
Then pipeline has value == "hello world"
````
* Run the test by right-clicking on the _TestRunner_ class and selecting _Run As JUnit Test_   Your story should run and show a green bar within the JUnit view.
 