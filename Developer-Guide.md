# Awesome Developer Guide
**Outline**
* [The Build Process](#the-build-process)

## The Build Process

After a few modifications to the base code, you may be interested in producing a new version for the users. Following are the steps for doing that:

1. **Build the project**. The project awesome.ide is built by executing an ant build.xml file located in awesome.ide/build. This ant file bundles the project as a single jar file and put it in the same build/ folder.
2. **Commit the new build**. The download section in [Installation Instructions](https://github.com/OpenUniversity/AOP-Awesome-Legacy/wiki/Installation-Instructions) points to the latest version of the jar file. Hence after a commit, the users are able to download the updated build.

Notes:

* The file build.properties was updated to include also the _resources_ folder in the build.
* ____After installing a new version it is recommended to start Eclipse with the _-clean_ flag.