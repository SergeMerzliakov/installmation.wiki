## Manual Release Creation Process
A very basic process that needs to be automated.

* merge to master
* checkout master
* gradlew clean build
* gradlew prepareVersionNumber
* gradlew libs
* update README.md
* update version and build in installmation project via GUI
