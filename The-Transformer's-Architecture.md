# General
This document describes the architecture of YAML Transformer briefly.

## Modules
The project has two major modules `org.opentosca.yamlconverter.main` and `org.opentosca.yamlconverter.yamlmodel`.
* **main module**: Contains main interfaces, a class to interact with the console and converter classes, especially the switchmapper package contains all important classes to create Tosca XML objects from YAML objects (see workflow below)
* **yamlmodel module**: Contains model classes representing the YAML document. Main class is `ServiceTemplate`

There are other directories which contains minor important files or directories.
* **Examples**: Contains YAML files which have been converted from real Tosca XML documents
* **org.opentosca.model.tosca**: Contains classes for Tosca XML reading/writing
* **org.opentosca.model.staticresources**: Contains static resources for `org.opentosca.model.tosca`
* **YamlUMLModel**: Contains **yamlmodel** classes as UML, but is not maintained anymore
* **YamlToXmlExamples**: Old converting examples; will be deleted soon

## Dependencies

## Workflow