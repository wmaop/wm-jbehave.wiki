# Running JBehave tests

To run tests, ensure you are in the Java Perspective, right click on to the project and select Run As -> JUnit Test

If you are using an Integration Server instance is on a different machine or have credentials different to the default you'll see connection errors in the Console.
```
Using timeout for story exception.story of 300 secs.
java.net.ConnectException: Connection refused: connect
    at com.wm.app.b2b.client.Context.invoke(Context.java:986)
```
In this case you need to specify some arguments in the Run As -> Run Configurations...     Select the JUnit test for your project in the left hand pane
On the Arguments tab, specify VM arguments of:
* -Dwm.server.host=<hostname>   -  Specify the hostname you're connecting to, default is localhost
* -Dwm.server.port=<port number>   -   Default port number is 5555, change to the HTTP port if different
* -Dwm.server.username=<user name>   -  Default user name is Administrator
* -Dwm.server.password=<password>   -   Default password is manage

![Setting the host when running](images/runningSettingHost.PNG)

Apply the settings and re-run the test