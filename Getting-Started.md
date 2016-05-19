# Installation

* Ensure you've installed the wm-aop jars and the framework is operational.  The notes at [Installation within Integration Server](https://github.com/wmaop/wm-aop/wiki/Installation-within-Integration-Server) will help get you up and running.
* Follow the [Installation](Installation) notes to set up the JBehave plugin for Designer.

# Installing the Sample package

Download _OrgWmAOPSample_ from the [Downloads](Downloads) page.   Add it to your IS instance and verify it appears in Designer.

The package contains:
* Services on which the tests execute - Your normal business like functionality
* A top level _src_ folder which follows the Java Maven naming convention and in which the test functionality is stored
* etc.... to be continued...

### Applying the dependency manually
Applying the test dependency manually is not ideal and forces the same action every time the package is loaded for use in Designer as well as complicating automated testing.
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