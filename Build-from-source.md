This page explains how to build the executable jar file from source code using maven. The jar file can be used as a library as well as a standalone executable.

# Prerequisites # 
- maven correctly installed
- all projects checked out:
  - org.opentosca.model.staticresources
  - org.opentosca.model.tosca
  - org.opentosca.yamlconverter.main
  - org.opentosca.yamlconverter.yamlmodel

# Build process #

**1. Step**
the first step is to make sure you have the following two artifacts installed:
- org.opentosca.model.staticresources
- org.opentosca.model.tosca

this can be done by going into each subdirectory and executing `mvn install`

**2. Step**

two artifacts are going to be generated:
- org.opentosca.yamlconverter.main-X.Y.jar
- org.opentosca.yamlconverter.main-X.Y-jar-with-dependencies.jar

the jar file with the dependencies 