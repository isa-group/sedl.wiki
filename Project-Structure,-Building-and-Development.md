# Project Structure

SEDL is currently developed as a Maven project with serveral modules.
Each project generates a .jar file, that can be used as a library in your own projects. Currently, we do not deploy those jars in any public repository (such as Maven Central). Thus you have to download and build the project to get the libraries.
Next we enumerate and describe each module:

### SEDL-MetaModel

This project defines the MetaModel of SEDL. It describes common information model that can be described any of the syntaxes available for the language (currently XML, SEDL4People, and JSON). The project contains the metamodel of information in Eclipse Papyrus and standar Eclipse .uml formats, and provides also, a set of XML schemas that represent such information (the schemas are generated directly from the UML diagrams with the eclipse exportation utility). **You can see an static version (jpg images) of the current UML metamodel [here](https://github.com/isa-group/SEDL/wiki/SEDL-Meta-Model)**

### SEDL-Core:
### jLibSEDL:
### SEDL4People:
### SEDL4JSON:
### SEDL Modules Manager:



## Companion Projects

There are several additional projects that can be of interest for you if you want to work with SEDL documents and experiments:

### SEDL Analyzer

This [project](https://github.com/isa-group/SEDL-Analyzer) provides serveral utilities and operations to analyze SEDL documents. If you want to automate the extraction of information or the processing of data based on SEDL documents, this is your [project](https://github.com/isa-group/SEDL-Analyzer).

### Charts4SEDL
This [project](https://github.com/isa-group/Charts4SEDL) enables the specification of common charts (such as Histograms or BoxPlots) in SEDL documents as statistical analyses.
Additionally, this project extends the capabilityes of the SEDL Analyzer as to computate and render those charts. You can see a demo of this module running at [EXEMPLAR](https://exemplar.us.es/demo/ChartsDemoWorkspace).

# Building 

In order to build the project, you will need to use the java development kit and maven.

# Development