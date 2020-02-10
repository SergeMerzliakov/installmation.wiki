##Manual Release Creation Process## 
A Very Basic Process that needs to be automated.

* merge to master
* checkout master
* gradlew test
* gradlew jar libs
* gradlew prepareVersionNumber
* update version and build in installmation project via GUI
