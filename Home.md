# Project description
This repository features a set of tools/applications designed to make experiments with Reinforcement Learning algorithms on control tasks with continuous state and action spaces. Experiments are designed using a GUI to make things easier to end-users.
## Main applications:
- [[RLSimion|RLSimion]]: a C++ console application that does the actual Reinforcement Learning, taking an XML file as input and generating a log as output.
- [[SimionSrcParser]]: a C# program that parses the C++ code of a Simion app (only RLSimion, so far) and exports editable parameters to /config/definitions.xml
- [[Badger]]: a C# WPF GUI tool that allows to design the experiments to be run by RLSimion. Takes /config/definitions.xml and /config/apps/*.xml as input. The most important feature is that it allows the user to give several different values to each parameter ("fork" the parameter) and then spawn an experiment for each of the parameter value combinations. These experiments are grouped in batches that are sent over to remote machines, which return output files after the batch is finished
- [[Herd agent]]: a C# Windows service that needs to be installed in those machines intended to work as slaves from Badger. It caches all the input/output files in the [HerdAgentInstallDir]/temp directory and, on starting the service, it deletes all the files/directories older than 2 weeks

## Acknowledgements
The code features contributions from Unai Tercero (Badger and Herd Agent). The rest of the code has been written and is maintained by Borja Fernández-Gauna, so any question related to it can be directed to my email address: borja.fernandez'at'ehu.eus.