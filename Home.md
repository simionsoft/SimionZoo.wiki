This repository features a set of tools/applications designed to make experiments with Reinforcement Learning algorithms on control tasks with continuous state and action spaces. Experiments are designed using a GUI to make things easier to end-users.
There are 3 main applications:
- RLSimion: a C++ console application that does the actual Reinforcement Learning, taking an XML file as input and generating a log as output.
- Badger: a C# WPF GUI tool that allows to design the experiments to be run by RLSimion. The most important feature is that it allows the user to give several different values to each parameter ("fork" the parameter) and then spawn an experiment for each of the parameter value combinations.
- Herd agent: a C# Windows service that needs to be installed in those machines intended to work as slaves from Badger.

Acknowledgements:
Although not all the code has been written by me (check the commit log), this repository is maintained by me (Borja Fernández Gauna), so any question related to it can be directed to my email address: borja.fernandez'at'ehu.eus.