# Structure
Stories are created as a set of scenarios, each with sequential steps,   The steps 
* **Given** - This is the set up of the test where there can be one or more steps
* **When** - A single step to invoke the service you want to test
* **Then** - Multiple steps to verify that the Given and Invoke have the expected returns.

An example Scenario within a story is:
````
Scenario:
Given pipeline values inString1 = "hello"; inString2 = "world"
When invoke pub.string:concat without idata
Then pipeline has value == "hello world"
````
The _Given_ is setting up two pipeline values.    The _When_ is invoking a service without passing and additional IData in the pipeline.  The _Then_ performs a test on the pipeline looking for value to be of that string.  If the test fails then the unit test will fail, red bar and the step in error highlighted with a cross.   It also shows what the problem could be in the Failure Trace   E.g.:

![Failed execution of a story](images/syntaxFailedStory.PNG)

The word _And_ can be used as a synonym, in place of Then to make it more readable when there are multiple Then statements in a Scenario:
````
Scenario:
Given pipeline values inString1 = "hello"; inString2 = "world"
When invoke pub.string:concat without idata
Then pipeline has value == "hello world"
And pipeline has inString1 == "hello"
````

# Types of functionality
## Pipeline values
Supplying idata on invoke
Using given to supply a value instead of idata
Using given to overwrite idata supplied values
## Mocks
returning data
expressions
## Assertions
Conditional or always
position as before or after, not invoke
Always verify
## Exceptions
Defining exceptions to be thrown in place of a service or before/after to interrupt flow
Checking exception otherwise test fails
 
# Syntax
Each line in the story is made up from a step statement based on set phrases.  The phrases are shown below in the table.
Each step must appear on its own line so ignore the word wrapping in the table due to formatting limitations within the wiki space.

* Parameter place holders are shown as $...$ and should be replaced with actual values
  + **$jexVariableExpression$** one or more expressions to set a pipeline value in the form of _name = value_ such as _myVar = "hello"_   Where there is the need to set more than one variable, seperate with a semi-colon, e.g: _a = 1; b = "two"_
  + **$serviceName$** The fully qualified webMethods namespace of a service, eg: org.wmaop.pub.connectivity:doSomething
  + **$idataFile$** A file containing data in the IData format (The same XML format as that when you capture a pipeline) File references to IData are relative from the src/test/resources directory so, for example, specifying data/pubresponse.xml as the name would pull the file from src/test/resources/data/pubresponse.xml
  + **$jexlPipelinExpression$** An expression in JEXL format that tests the contents of the pipeline and returns a boolean value of true to indicate the expression has passed its test.  See the page detailing JEXL Expressions for more information about the format.

| Given | Purpose | Description |
| --- | --- | --- |
| **Given pipeline values** _$jexlVariableExpression$_ | To set up pipeline variables prior to a test execution	| Sometimes setting up complete IData structure might seem overkill, such as the simple test above. This step allows the declaration of one or more simple variables to be inserted into the pipeline. It is a JEXL statement expression so JEXL syntax applies. Where more than one variable is defined, each must be separated by a semi-colon. <br>E.g: _Given pipeline values inString1 = "hello "; inString2 = "world"_ |
| **Given mock** _$serviceName$_ **always returning** _$idataFile$_ | To create a mock that always returns the same IData content | Replace _serviceName$_ with the name of the service and specify $idataFile$ as the relative source of the IData file |
| **Given mock** _$serviceName$_ **returning** _$idataFile$_ **when** _$jexlPipelineExpression$_ | Returns content only when the pipeline matches the JEXL expression | This step allows content to be conditionally returned if the _$jexlPipelineExpression$_ expression matches the content of the pipeline that is submitted by the invoke. When matching, the contents of the $idataFile$ file are set in the pipeline. |
| **Given** _$assertionId$_ **assertion** _$interceptPoint$_ **service** _$serviceName$_ **always** | Creates an assertion to unconditionally count the number of invocations | E.g: **Given** _EnrichAssertion_ **assertion** _before_ service org.wmaop.pub.functinality:doSomething **always** |
Given $assertionId$ assertion $interceptPoint$ service $serviceName$ when $jexlPipelineExpression$	 	 
Given exception $exception$ thrown calling service $serviceName$ always	 	 
Given exception $exception$ thrown calling service $serviceName$ when $jexlPipelineExpression$	 	 
When	 	 
When invoke $serviceName$ with $idataFile$	 	 
When invoke $serviceName$ without idata	 	 
Then	 	 
Then assertion $assertionId$ was invoked $invokeCount$ times	 	Verification that an assertion was executed.
Then service $serviceName$ was invoked $invokeCount$ times	 	Useful to check that a mock was invoked a number of times. Only works with mocks, not general services
Then pipeline has $jexlPipelineExpression$	 	 
Then exception $exception$ was thrown	 	 
 	 	 
Then show pipeline in console	See the state of the returned pipeline	When debugging failing tests, using this step will display in the console the values returned from the service called in the When. Remove this step once the test passes otherwise it causes unnecessary output during test runs.