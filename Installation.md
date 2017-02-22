The JBehave plug-n for Designer gives syntax highlighting and content assist when you open stories.   While not necessary to author and execute JBehave test, it makes for a more productive and intuitive experience.

Note that Designer 9.0 and earlier will not work with the JBehave plugin.  Run it in a regular vanilla Eclipse or a 9.5 or later version of Designer.

# Pre-requisits

Ensure you've deployed the wm-aop framework and made the changes necessary as described on the [Installation within Integration Server](https://github.com/wmaop/wm-aop/wiki/Installation-within-Integration-Server) page.

# Adding the plugin to Designer
Start Designer then:
* From the menu bar, select _Help_  then _Install New Software..._
* Click the _Add..._ button
* Enter a name of: _JBehave_
* Add the the new site location of _http://jbehave.org/reference/eclipse/updates/_  and click OK
![Adding JBehave as a location](images/addRepository.PNG)
* Select the JBehave feature
![Selecting the JBehave feature](images/installAddFeature.PNG)
* Follow standard Eclipse installation procedure (Next -> Next -> I accept.... -> Finish) and restart Designer when prompted

# Configuring the JBehave plug-in
JBehave when used for Java development, looks in the project folders for classes that are configured for JBehave tests.  The plugin needs to look for the wm-jbehave test runner that will execute the stories.

Once installed, configure the plug-in within Designer by going to the menu bar and:
* Select _Window_ followed by _Preferences_
* On the left of the pane click on _JBehave_ and select _Class Scanner_
* In the filter pattern, enter _org.wmaop.bdd.jbehave_ and click the _Include_ button below.   After clicking the button, you can drag the slider on the scroll box above to verify its been added to the bottom of the list
![Example of story highlighted by plug-in](images/configurePreferences.PNG)
* Click _OK_ to finish the configuration

The purpose of this configuration is so that files under _src/test/resources_ ending in .story are recognised and shown with a different icon:

![Example of story folder](images/configurationStoryFolder.PNG)

And when opened, stories will appear with the same icon in the editor and have highlighted text

![Example of story highlighted by plug-in](images/configurationSampleStory.PNG)