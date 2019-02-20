# SimionZoo
This project features a set of tools/applications designed to make experiments with Reinforcement Learning algorithms on control tasks with continuous state and action spaces. The main goal is to provide an easy-to-use environment in which end-users (no programming skills required) can design, run, and monitor/view experiments, and then analyze the results. The most prominent features are:
- Experiment parameters can be given a set of values to perform a parameter sweep
- All the different combinations can be run in parallel using the built-in distributed execution mode
- It supports Windows (x86 and x64) and Linux (x64).

## Instructions
End-users should read this [[guide|user-guide]].
Developers should read this [[guide|developer-guide]].

## Main applications:
- [[RLSimion|RLSimion]]: a C++ console application that does the actual Reinforcement Learning, taking an XML file as input and generating a log as output.
- [[SimionSrcParser]]: a C# program that parses the C++ code of a Simion app (only RLSimion, so far) and exports editable parameters to /config/definitions.xml
- [[Badger]]: a C# WPF GUI tool that allows to design experiments and run them locally or in remote machines.
- [[Herd agent]]: a C# Windows service that needs to be installed in those machines intended to work as slaves from Badger.

The folder structure is described [[here|Folder structure]]

The basic programming rules are given [[programming rules|Programming rules]].

[[Here| Visual Studio 2015 stuff]] you can find how to set directories in new projects and some Visual Studio 2015/2017-related stuff. A mini-tutorial on how to use GitHub from Visual Studio 2015/2017 [[here|GitHub from Visual Studio 2015]].

## Acknowledgements
The code features contributions from:
- Unai Tercero (Badger and Herd Agent)
- Asier Rodríguez (Bullet worlds)
- Alejandro Guerra (Badger and Herd Agent)
- Roland Zimmermann (Badger, OffPAC, INAC, Tile Coding, ... and all about CNTK and Deep RL)  

Except a few fixes by others (check the commmits), the rest of the code has been written and is maintained by Borja Fernández-Gauna from the Group of Computational Intelligence at the University of the Basque Country (UPV/EHU), so any questions/suggestions can be directed to my email address: borja.fernandez'at'ehu.eus.