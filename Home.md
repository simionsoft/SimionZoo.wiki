# Project description
This repository features a set of tools/applications designed to make experiments with Reinforcement Learning algorithms on control tasks with continuous state and action spaces. Experiments are designed using a GUI to make things easier to end-users.
## Main applications:
- [[RLSimion|RLSimion]]: a C++ console application that does the actual Reinforcement Learning, taking an XML file as input and generating a log as output.
- [[SimionSrcParser]]: a C# program that parses the C++ code of a Simion app (only RLSimion, so far) and exports editable parameters to /config/definitions.xml
- [[Badger]]: a C# WPF GUI tool that allows to design experiments and run them locally or in remote machines.
- [[Herd agent]]: a C# Windows service that needs to be installed in those machines intended to work as slaves from Badger.
## Programming style:
Quoting the guys from Epic Games:

> Brace wars are foul

We think readability and a coherent style is the only thing that matters when it comes to adopting a certaing programming style. So, please, unless you are suggesting something that would be an objective enhancement to the code, adhere to our basic [[programming rules|Programming rules]].

## Acknowledgements
The code features contributions from Unai Tercero (Badger and Herd Agent). The rest of the code has been written and is maintained by Borja Fernández-Gauna, so any question related to it can be directed to my email address: borja.fernandez'at'ehu.eus.