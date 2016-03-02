Maven gives an easy way to manage package/project dependencies and provide a consistent way for developers to automatically set up projects within Eclipse.

Running JBehave tests results in the execution of a java class, finding the tests within a directory then exercising these tests against a running IS (Local by default but can be a server elsewhere).   There is no explicit need for the tests to be located within the IS package which they are being tested.  ﻿A test project therefore can be a stand alone Java project that only runs tests.

To set up as a separate project:
* Create a regular Maven Java project with an empty POM
* In the POM add a single dependency to the latest version:
````
<dependencies>
    <dependency>
        <groupId>org.wmaop.jbehave</groupId>
        <artifactId>wm-jbehave</artifactId>
        <version>1.0.0</version>
        <scope>test</scope>
    </dependency>
</dependencies>
````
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
* Create a Java class in src/test/java/test.    Call it TestRunner and put in the following content.   This is the file you will right-click and Run As JUnit Test when you want to execute tests.
````
package test;
import org.junit.runner.RunWith;
import org.wmaop.bdd.jbehave.JBehaveRunner;
import de.codecentric.jbehave.junit.monitoring.JUnitReportingRunner;
 
@RunWith(JUnitReportingRunner.class)
public class TestRunner extends JBehaveRunner {}
````
* Create your first story.  Right click on _src/test/resources/stories_ and select New -> Other then choose JBehave Story (Or type 'story' at the top)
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
* Run the test by right-clicking on the TestRunner class and selecting _Run As JUnit..._   Your story should run and show a green bar on the JUnit view.
 