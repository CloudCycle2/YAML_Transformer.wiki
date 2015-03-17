This page explains how to build the executable jar file from source code using maven. The jar file can be used as a library as well as a standalone executable.

# Prerequisites
- Maven correctly installed
- All projects checked out:
  - org.opentosca.model.staticresources
  - org.opentosca.model.tosca
  - org.opentosca.yamlconverter.main
  - org.opentosca.yamlconverter.yamlmodel

# Build process

### 1. Step
The first step is to make sure you have the following two artifacts installed:
- org.opentosca.model.staticresources
- org.opentosca.model.tosca

This can be done by going into each subdirectory and executing `mvn install`.

### 2. Step

Now that everything is prepared all you need to do is to execute `mvn install` in the main directory for the parent pom. 

Two artifacts are going to be generated:
- org.opentosca.yamlconverter.main-X.Y.jar
- org.opentosca.yamlconverter.main-X.Y-jar-with-dependencies.jar

The jar file with the dependencies can be used as a library and standalone executable.
The jar file without the dependencies can be used if there are conflicts with the used resources.

# Execution

Just execute
`java -jar org.opentosca.yamlconverter.main-X.Y-jar-with-dependencies.jar`

_Note: The yaml converter does not have a gui. Everything needs to be done within the console ui._