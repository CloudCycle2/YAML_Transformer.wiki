# Initial Import

The _YamlUMLModel_ is the project where the data model is located in. 

1. Execute the join.bat (or join.sh on unix) script
2. Start up Visual Paradigm. 
3. Goto File -> Import -> XML: "YamlUMLModel/model/project.xml"
4. Save Project -> "YamlUMLModel/project.vpp"
5. Done!

Everyone has a local visual paradigm project. The things that are synchronized are components, class diagrams, associations, etc. 

# Committing Changes

1. Goto File -> Export -> XML: "YamlUMLModel/model"
2. Check XML_Structure to _Traditional_
3. Check Every _Diagram_ and every _Model Element_ (Do not check _Export project_!)
4. Press Export
5. Execute the split.bat (or split.sh on unix) script
6. Make a commit (.gitignore automatically chooses which files to commit)

# Fetching Changes

1. Fetch + Rebase
2. Execute the join.bat (or join.sh on unix) script
3. Goto File -> Import -> XML: "YamlUMLModel/model/project.xml"