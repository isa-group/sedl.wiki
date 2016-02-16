# Project Structure

SEDL is currently developed as a Maven project with serveral modules.
Each module generates a .jar file that can be used as a library or resources in your own projects. Currently, we do not deploy those jars in any public repository (such as Maven Central). Thus you have to download and build the project to get the libraries.
Next we enumerate and describe each module:

### SEDL-MetaModel
This project defines the MetaModel of SEDL. It describes common information model that can be described any of the syntaxes available for the language (currently XML, SEDL4People, and JSON). The project contains the metamodel of information in Eclipse Papyrus and standar Eclipse .uml formats, and provides also, a set of XML-Schemas that represent such information (the schemas are generated directly from the UML diagrams with the eclipse exportation utility). **You can see an static version (jpg images) of the current UML metamodel [here](https://github.com/isa-group/SEDL/wiki/SEDL-Meta-Model)**

### SEDL-Core
This project contains java clases that instantiate the metamodel described in the previous project. Specifically, it takes the XM-Schemas and uses JAXB to generate automatically the classes that represent the elements of such schemas (and consquently those of the MetaModel of SEDL). Additionally, it contain customizations and helper classes that support the creation of SEDL experimental descriptions as Java objects, loading and saving those objects information as files using differente syntaxes, etc.

### SEDL4People
This project defines a plain text syntax for specifying the . In provides utilities for parsing and generating SEDL documents using the SEDL4People syntax. If you want to learnt those syntax and see several examples, please see the [SEDL Help](https://exemplar.us.es/ideas-sedl-language/language/help).


### SEDL4JSON

### jLibSEDL

### SEDL Modules Manager:



## Companion Projects

There are several additional projects that can be of interest for you if you want to work with SEDL documents and experiments:

### SEDL Analyzer

This [project](https://github.com/isa-group/SEDL-Analyzer) provides serveral utilities and operations to analyze SEDL documents. If you want to automate the extraction of information or the processing of data based on SEDL documents, this is your [project](https://github.com/isa-group/SEDL-Analyzer).

### Charts4SEDL
This [project](https://github.com/isa-group/Charts4SEDL) enables the specification of common charts (such as Histograms or BoxPlots) in SEDL documents as statistical analyses.
Additionally, this project extends the capabilityes of the SEDL Analyzer as to compute and render those charts in HTML pages. You can see a demo of this module running at [EXEMPLAR](https://exemplar.us.es/demo/ChartsDemoWorkspace).

# Building 

In order to build the project, you will need:
*  The java development kit (JDK). This project requires a JDK version 1.6 at minimum (we have testes and compiled it with v1.7 and v1.8 without any problem)
*  Maven.

# Development