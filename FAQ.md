# FAQ

| Question | Answer |
| --- | --- |
| What do I specify in the Given if there are no inputs or mocks required | Given is an optional step so if there's no mock or other set up required, the first step can be a When |
| My tests fail with com.wm.app.b2b.server.UnknownServiceException: org.wmaop.reset:resetAdviceAndDisable | Ensure the pkg-wm-aop is installed on the IS server you're connecting to in the features.properties file |
| Errors appear which look like they're from the remote call to the test server | Check that that AOPChainProcessor is registered in the invokemanager.cnf - see the installations instructions for wm-aop |
| Step fails and shows "Step is pending!" | Check the console tab for errors |
| invokemanager.cnf loses the edit changes after adding the processor to it. | Check the server.log for [ISS.0015.0002E] or "invokemanager.cnf" to see if class not found.  If so, check paths for correct jars in correct location and typos in the class name added to invokemanager.cnf |
| My test has unexpectedly failed at a Then step | Check for a WARN message appearing in the Console output that indicates if an exception has been caught. In this example the service invoked has an error in it. The test is not expecting an exception so the Then is checking for pipeline values that don't exist. The first line is a warning from the invoke. the second and third entry is where the test failed when it tried to look for a value. Always check for the exception warning when looking at test failures, as shown in the example below<br><br>_2015-11-11 16:33:14 WARN  BddTestBuilder:41 - Caught Exception while invoking [test:failure] this may not be the expected exception and could cause premature step failure. <br>Error is: / by zero - java.lang.ArithmeticException<br>2015-11-11 16:33:14 WARN  JexlEngine:329 - org.wmaop.bdd.steps.PipelineJexlStep.<init>@14![0,5]: 'value == 'hello world';' undefined variable value<br>2015-11-11 16:33:14 INFO  BddTestBuilder:86 - Pipeline contents:<br>-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-<br><?xml version="1.0" encoding="UTF-8"?><br><IDataXMLCoder version="1.0"><br>  <record javaclass="com.wm.data.ISMemDataImpl"><br>_ |  
| Test fails with `java.lang.ClassCastException: java.lang.String cannot be cast to java.lang.Boolean` | Make sure you are testing for equality with == (equals) and not = (assignment) |


