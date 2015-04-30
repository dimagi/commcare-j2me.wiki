These are instructions on how to setup the ability to debug javarosa tests using Android Studio.
 * Assuming you already have a project module that builds the main javarosa code (found in core/src) then add the test directory (core/test) to the same module.
 * navigate to Build -> Edit Configurations, click the '+' button and add a new application
   * name the new application "Javarosa Unit Tests"
   * set the "Main class" field to "j2meunit.textui.TestRunner"
   * set the "Program arguments" field to the test class you want to debug, for instance "org.javarosa.xpath.test.XPathEvalTest" will run core/test/org/javarosa/xpath/test/XPathEvalTest.java
   * set the working directory to point to core/test directory in the javarosa codebase