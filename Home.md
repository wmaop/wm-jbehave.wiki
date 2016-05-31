# Welcome
This Project enables Behavioural Driven Unit Testing within webMethods Designer allowing you to easily perform Test Driven Development (TDD) authoring of unit tests for your Integration Server Flow services.  

# 3 Steps to testing success
![Author tests then run stories within Eclipse, Maven, Ant or your favourite JUnit runner](https://raw.githubusercontent.com/wiki/wmaop/wm-jbehave/images/homeThreeSteps.PNG)

# Getting started
* Gain an [understanding of how the mocking works](https://github.com/wmaop/wm-aop/wiki/Understanding-how-the-mocking-works) so that you are clear on the terms and principles used.
* Make sure you've followed the [installation instructions for wm-aop](https://github.com/wmaop/wm-aop/wiki/Installation-within-Integration-Server) - Without that install, wm-jbehave will not work as it requires the wm-aop functionality configured and the OrgWmAOP package deployed.
* Follow the [installation instructions to deploy and configure Designer](Installation) so it runs the JBehave plugin and correctly searches for stories
* Install the OrgWmAOPSample IS Package and try running the sample stories.  Use the [Getting Started notes](Getting-Started) to help you understand the basics.
* Have a look at the [structure of how the files are organised](Project-set-up-and-package-options) either with your IS package or stand-alone
* [Try creating some of your own tests](Syntax-for-creating-JBehave-stories)
* Take a look at how using the _wm-aop_ functionality you can [create mocks externally using RESTful calls from other tools](https://github.com/wmaop/wm-aop/wiki/Creating-mocks-from-RESTful-calls)