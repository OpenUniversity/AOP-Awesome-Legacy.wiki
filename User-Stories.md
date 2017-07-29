# Awesome User Stories
1. [Testing Support for an Aspect Mechanism Project](#testing-support-for-an-aspect-mechanism-project)

## Testing Support for an Aspect Mechanism Project
When the user creates an aspect mechanism project, a corresponding test project is automatically generated. The project has the following basic structure:
```
<am_proj_name>.test
   testapp_id1/
   testapp_id2/
   ...
   testapp_idn/
   test/
   weaving_trace/
   build.xml
```

In each testapp folder, the user defines a test application (e.g., a Stack.java class with a StackCoord.java as the coordinator). Executing the ant file (build.xml) first compiles & weaves the content of each testapp folder under Awesome. Awesome produces a weaving trace file for each testapp that is put in the weaving_trace folder. A trace file contains information about the weaving process, e.g., how many shadows were reified in each class. The ant file continues with executing all the JUnit test cases that are defined in the test/ folder. These test cases are defined by the user where a single test case is defined for each testapp. In each test case, it is checked that the weaving process of a particular app is indeed as expected.

Each trace file should have the following format:
```
class: aspects.cool.StackCoord.java
num_reified_shadows: 10
reified_shadows: shadow_sig1, shadow_sig2...

class: ...
```

**Implementation Notes:**
* An environment variable WEAVING_TRACE_FILE should be set (via launch config) with the name of the out trace file.
