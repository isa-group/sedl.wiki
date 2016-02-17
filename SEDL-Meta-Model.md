# SEDL Meta-Model

General view of an experiment. For us, a **basic experiment** comprises of _Context_, _Hypothesis_, _Design_, and _Configuration_. The _Configuration_ contains several _Execution_s, that can contain several _AnalysisResult_s.

![](https://www.dropbox.com/s/pws94lgkyf3764u/SEDL-Experiment-metamodel.png?dl=1)

An Basic experiment has a context,that comprises of a set of subjects, organizations and projects:

![](https://www.dropbox.com/s/9fa8d7wms9fe3s8/SEDL-Context-Metamodel.PNG?dl=1)

SEDL support three different kinds of hypotheses: descriptive, differential and relational. 
* Descriptive hypotheses state simple assertions about the data sample collected in the experiment (e.g. the average value of the height variable in the sample is bigger than two meters).
* Differential hypotheses state that the value of one or more outcome variables is different under some circumstances , (e.g. the average value of the body temperature is different in the control group and the treatment group).
* Relational hypotheses state that a specific relation about two variables is hold. For instance, the value of body temperature is linearly correlated to the value of the dose variable.

![](https://www.dropbox.com/s/325299czqjxxkcv/SEDL-Hypothesis-Metamodel.PNG?dl=1)


The design of an experment in SEDL is described in the following diagram:
![](https://www.dropbox.com/s/4rimcz6sbin50v5/SEDL-Design-Metamodel.PNG?dl=1)