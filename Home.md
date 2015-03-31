Welcome to the YAML_Transformer wiki!

# What is the YAML Transformer?
In general YAML Transformer is a library to convert YAML to XML in the area of Tosca and Cloud Computing. Until now [OpenTOSCA](http://www.iaas.uni-stuttgart.de/OpenTOSCA/) is only able to read infrastructure data written in XML. With the YAML Transformer we are now able to provide instantiation data as YAML. Of course this will then be converted to XML so that the original container can read and process it.

The YAML Transformer can be included as a library or as a command line tool, e.g. for testing purposes. For a library purpose please take a look at the provided [pom.xml](https://github.com/CloudCycle2/YAML_Transformer/blob/master/pom.xml) to get the POM identifiers.

# How to use the YAML Transformer?
In order to use the YAML Transformer in your project as a library or as a command line tool, we've provided another page: [Click here](https://github.com/CloudCycle2/YAML_Transformer/wiki/How-to-use-the-YAML-Transformer).


# What is supported by the Transformer?
The YAML Transformer doesn't support every notation as well as not every Tosca YAML Specification.

## Specifications
The YAML Transformer is based on the TOSCA Simple Profile in YAML Version 1.0, Committee Specification Draft 01, 27 March 2014  
http://docs.oasis-open.org/tosca/TOSCA-Simple-Profile-YAML/v1.0/csd01/TOSCA-Simple-Profile-YAML-v1.0-csd01.pdf  
The "new" specification: http://docs.oasis-open.org/tosca/TOSCA-Simple-Profile-YAML/v1.0/TOSCA-Simple-Profile-YAML-v1.0.pdf  
The XML specification: http://docs.oasis-open.org/tosca/TOSCA/v1.0/os/TOSCA-v1.0-os.pdf

## Supported elements of specification
@ToDo


## Not supported elements
Currently we don't support the following elements of the YAML Service Template:
* imports
* groups