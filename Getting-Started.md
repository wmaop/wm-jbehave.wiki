# Installing the Samples package


# Loading the package into Designer


If errors exist in project, open the pom.xml file to check if the _wm-jbehave_ dependency is not found.  Verify that your Designer has access to the internet.  You can refresh the project if you correct the problem and its still not apparently working by right clicking on the project and selecting _Maven_ -> _Update Project..._ then clicking _OK_

## Set up where internet access is not available
In some cases you may not have internet access when setting up or running (But you've got this far in downloading...). 

### Applying the dependency manually
Applying the test dependency manually is not ideal and forces the same action every time the package is loaded as well as complicating automation testing.
* Download the _wm-jbehave_ jar file from the downloads link
* In Designer, within the Java perspective, right click on the project and select _Disable Maven Nature_
* Again right click and select _Properties_
* Choose the _Java Build Path_, select the _Libraries_ tab then click _Add External JARs..._
* Select the downloaded _wm-jbehave_ jar file

This should now resolve the problem and no red 'X' should exist against any file.

### Local maven
Setting up locally resolved Maven files is possible.

# Running the stories

# Looking at the package structure