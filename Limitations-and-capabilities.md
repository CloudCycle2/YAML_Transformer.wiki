This page describes the limitations of the  "YAML Transformer".
If you want to know, what is meant with "YAML Transformer", [click here](https://github.com/CloudCycle2/YAML_Transformer/wiki).

# General
For the remainder of the page the following abbreviations are used:  
"transformer" for the here described "YAML Transformer".  
"yaml spec" for the used specification [(click here for more information)](https://github.com/CloudCycle2/YAML_Transformer/wiki#specifications).

Dots are used in the yaml examples instead of the leading spaces.

# Limitations on Strings
If you want to use a String containing a ":" or "{" (e.g. for a JSON string), you need to put the whole string into double quotes, e.g. "{key:value}".
If you need to set a string within that string, you have to use single quotes, e.g. you need to write "{key:'my-string'}"

This is important, because braces are interpreted as a (Hash-)Map by the transformer. 
The double quotes mask the braces.

File extensions in artifact types should be set within brackets (e.g.: "[war]" but without the double quotes)

# Not supported elements

## Node template 
NodeTemplates in YAML can have interfaces and artifacts, however those properties are currently not supported and ignored.

## DeploymentArtifact
Currently not supported.

## Requirements
Requirements are currently not supported as the definition in the yaml spec stands in conflict with the yaml standard.
It is possible to use a capability instead.

## Interfaces
If interfaces are used, we can't support the implementation name (or any other property) given in YAML, because the Tosca classes don't support this.
Example:  
node_type:  
..interfaces:  
....InterfaceA:  
......operationX:  
........implementation: something

Here, the implementation "something" is lost at the moment.



# Supported elements
## ImplementationArtifact
Only ImplementationArtifacts are supported in YAML -> all artifacts in NodeTypes are converted to ArtifactTemplates 
which are used by a corresponding ImplementationArtifact of a NodeTypeImplementation.

## Capability
CapabilityTypes are supported like this:  
node_templates:  
..nodeTemplateFoo:  
....capabilities:  
......capability_name:  
........type: capabilityTypeName

capability_types:  
..capabilityTypeName:  
....derived_from: XY  
....[etc.]

## Relationship
Relationship types are supported now, but only with an interface.
Example:  
relationship_types:  
..typeA:  
....derived_from: typeRoot  
....description: DESCRIPTION  
....interfaces:  
......[...]  
....valid_targets: [CapabilityXY]  

# Supported YAML and XML Types
In YAML and XML exist some predefined types which can be used directly and don't have to be declared explicitly. The YAML specification calls this types "normative type definitions" and "non-normative type definitions" whereas the XML specification calls them "Base Types" and "Specific Types". Most of them are similar in YAML and XML and only their names differ, thus we've created a mapping from YAML to XML where we defined which YAML type is mapped to an XML type (one-to-one relation):

## tosca.relationships.X
- Root => RootRelationshipType
- DependsOn => DependsOn
- HostedOn => HostedOn
- ConnectsTo => ConnectsTo

## tosca.capabilities.X
- Root => RootCapabilityType
- Feature => FeatureCapability
- Container => ContainerCapability
- Endpoint => EndpointCapability
- DatabaseEndpoint => DatabaseEndpointCapability

## tosca.nodes.X
- Root => RootNodeType
- _Compute => Server_
- _SoftwareComponent => OperatingSystem_
- WebServer => WebServer
- WebApplication => WebApplication
- DBMS => DBMS

**Not supported here:** ObjectStorage, BlockStorage, Network

## tosca.artifacts.X
- Root => RootArtifactType
- File => FileArtifact
- _impl.Bash => ScriptArtifact_

## Mapping Notation
- For each type category (relationships, capabilities, node types, artifacts) there is a base name like _tosca.nodes._ and X is the specific name
- The mapping is defined as YAML => XML
- _cursive_ words mark a mapping which is more or less a guess