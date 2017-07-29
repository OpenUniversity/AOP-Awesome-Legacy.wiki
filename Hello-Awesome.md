# Hellow Awesome
This guide explains the whole process of defining an aspect mechanism for a (very) simple yet meaningful DSAL using Awesome. The guide builds on the knowledge given in the [Getting Started](https://github.com/OpenUniversity/AOP-Awesome-Legacy/wiki/Getting-Started) guide.

## Comprendo: a DSAL for Tracing

Here explain about the target DSAL...

## Testing the Awesome Project

Assume the Awesome project is called aw.validator. We will create another Java project called aw.validator.test to test the composite weaver.

* Create a Java project called aw.validator.test.
** Create base/Stack.Java, base/Main.java, aspects/StackValidator.java.
* Add External Jar dependencies to the test project: aspectjrt.jar, aspectjtools.jar.
  * A a dependency to Awesome project. Set it before aspectjtools.jar in the Build Order.
* Create a Launch Configuration aw.validator.test.weave under the test project. This Launch compiles and weaves the test project under Awesome. The file woven.jar holds the results.
  * set Main to org.aspectj.tools.ajc.Main.
  * Provide the following arguments: -1.5 -outjar woven.jar src/base/Main.java src/base/Stack.java src/aspects/StackValidator.java
* Create a Launch Configuration aw.validator.test.execute under the test project. This one executes the Main in woven.jar.
  * set Main to base.Main.
  * Add to the Classpath woven.jar. Place it before aw.validator.test.

We are finished. Now when you make changes to the Awesome project and you want to test them:
* Execute the weave launch.
* Execute the execute launch.