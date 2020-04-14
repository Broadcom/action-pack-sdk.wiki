# Create a new project
Use the [action-pack-archetype](https://github.com/Broadcom/action-pack-archetype) to create a template Maven project for your custom action pack:

```
mvn archetype:generate -B -DarchetypeGroupId=com.broadcom 
                          -DarchetypeArtifactId=action-pack-archetype 
                          -DarchetypeVersion=0.0.4 
                          -DgroupId=com.broadcom 
                          -DartifactId=my-action-pack 
                          -Dversion=1.0-SNAPSHOT
```
Based on the applied Maven archetype the following project structure will be created:
```
my-action-pack
|-- src
| |-- main
|   |-- java
|   | |-- com
|   |   |-- broadcom
|   |     |-- CustomAction.java
|   |     |-- CustomActionPack.java
|   |-- test
|     |-- com
|       |-- broadcom
|         |-- CustomActionTest.java
|-- pom.xml
```
Apart from a working sample implementation of an action pack (_CustomActionPack.java_), an action (_CustomAction.java_) and a JUnit 5 test for the action (_CustomActionTest.java_), it contains a pom-file that defines all required dependencies as well as the build steps that are needed to create a zip-archive that contains the generated action pack. The latter can be taken and installed as action pack in Automic Automation or Automic Continuous Delivery Automation.
# Build your action pack
Make sure that you're in the project folder and execute the following command:
```
mvn package
```
Maven will build the project and create an executable _jar_-file as well as a _zip_-file that contains the generated action pack.
# Install your action pack
Login to the Automic UI and switch to Administration. If the Plugin Manager UI plugin is installed you'll find the Packs section in the left-side navigation. You can use this view to manage already installed action packs and install new ones by upoading the zip-file that contains the action pack.  Click on Install From File, select your built _zip_-file and install your action pack!
