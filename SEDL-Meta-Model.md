# SEDL Meta-Model

According to the vision of SEDL. _Experiment_ is an abstract class to be extended by any domain-specific experiment. In order to support the description of domain-agnostic experiments, Experiment is also extended by the 'canonical' **BasicExperiment**, that describes all the details of the experiment using SEDL elements. A _**BasicExperiment**_ comprises of _Context_, _Hypothesis_, _Design_, and _Configuration_. The _Configuration_ contains several _Execution_, that can contain several _AnalysisResult_.

![](https://www.dropbox.com/s/pws94lgkyf3764u/SEDL-Experiment-metamodel.png?dl=1)

An Basic experiment has a context,that comprises of a set of subjects, organizations and projects:

![](https://www.dropbox.com/s/9fa8d7wms9fe3s8/SEDL-Context-Metamodel.PNG?dl=1)

SEDL support three different kinds of hypotheses: descriptive, differential and relational. 
* Descriptive hypotheses state simple assertions about the data sample collected in the experiment (e.g. the average value of the height variable in the sample is bigger than two meters).
* Differential hypotheses state that the value of one or more outcome variables is different under some circumstances , (e.g. the average value of the body temperature is different in the control group and the treatment group).
* Relational hypotheses state that a specific relation about two variables is hold. For instance, the value of body temperature is linearly correlated to the value of the dose variable.

![](https://www.dropbox.com/s/325299czqjxxkcv/SEDL-Hypothesis-Metamodel.PNG?dl=1)


The _Design_ of an experment in SEDL specifies: the set of variables and constants (here called parameters) that are involved in an experiment, the populations of the experiment a description of the experimental individual, and the experimental design of the experiment. Note that the experimental desing describes the groups				that are created based on the population of the experiment and the sequence of treaments and measurements (named experimental protocol) that must be performed on each individual of each group in order to conduct the experiment.
![](https://www.dropbox.com/s/4rimcz6sbin50v5/SEDL-Design-Metamodel.PNG?dl=1)

The _Design_ delegates the details about treatments, groups, intended analyses, and the experimental protocol on a class named _ExperimentalDesgin_. SEDL supports two different ways of specifying the experimental design: using a predefined experiment design (among a set of classical examples such as 			Factorials, Latin Squares,etc.), or defining a cutom design:

![](https://www.dropbox.com/s/6wvgfeoc5nnayoh/SEDL-ExperimentalDesign-metamodel.png?dl=1)

The _Configuration_ of an SEDL experiment is a description of the specific factors affecting a the set of its executions, along with the specific details about how will be provided the inputs and outputs of the experiment in that specific context. By dividing the set of factors affecting an experiment in design and configuration, we aim to maintain a general and unique experiment design among experimental replications. 
In this sense, the experimental desigh should remain valid and consistent among replications in 		 order to allow the comparison of results and the identification of relevant variables in the context of the variable by comparing the results of multiple executions with different configurations.
Additionally, the configuration can contain two optional elements: the experimental procedure,  		that especifies how the experiment should be conducted in the specific environment of the 		configuration, and a context of the configuration (since each replication of the experimentcould be performed by different experimenters in different organizations).

![](https://www.dropbox.com/s/ssqp3d0w7n6g3je/SEDL-Configuration-Metamodel.PNG?dl=1)

In SEDL an _Execution_ represents an specific conduction of an experiment performed along a period of time that generates a set of results. Those resultas are usually a file containing a dataset that can be analysed using the intended analyses specified in the _ExperimentalDesgin_. Consequently, the _Execution_ contains a set of _AnalysisResult_.

![](https://www.dropbox.com/s/0eyqc1yhyrn5tkt/SEDL-ExperimentalExecutions-metamodel.png?dl=1)

The set of analysis, and analysis results that can be represented by SEDL are:

![](https://www.dropbox.com/s/ngzlh50cspzy4sb/SEDL-ExperimentalAnalysis-metamodel.png?dl=1)
