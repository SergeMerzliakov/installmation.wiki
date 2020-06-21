## Manual Release Creation Process
A very basic process that needs to be automated.

This process is not very good. Needs some MAJOR rework.

### OSX First
* merge to master
* checkout master
* gradlew clean build
* gradlew prepareVersionNumber
* gradlew libs
* update README.md
* update version and build in installmation project via GUI

### Windows (process is flawed, needs to be fixed)
* checkout master
* manually change build number in <repo>/build.number to 1 LESS than as Mac version (HACK!!)
* gradlew clean build
* gradlew prepareVersionNumber (sync up version in code with ant build.numnber version)
* gradlew libs jar
* Add build number to installmation-0.1.null.jar
* git revert all changes, as the correct build numbers and code are already tagged

