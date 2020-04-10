Use the [action-pack-archetype](https://github.com/Broadcom/action-pack-archetype) to create a template Maven project for your custom action pack:

```
mvn archetype:generate -B -DarchetypeGroupId=com.broadcom 
                          -DarchetypeArtifactId=action-pack-archetype 
                          -DarchetypeVersion=0.0.1 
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