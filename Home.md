# RL-Simion modules:

## RL-Simion
Main application. The second parameter passed to the executable (arv[1]) is the name of an XML parameter file (.xml), which is used to configure the complete experiment. Each experiment consists of an environment (with a reward function), a experiment definition (number of steps per episode, number of episodes, ...), and a SimGod in charge of controlling the environment.

The SimGod can run in any of these possible configurations:

* Actor-only. This mode is meant to be used with non-learning controllers, e.g. a PID controller
* Actor-critic. In this mode, the actor selects an action, the critic receives a reward and learns the value, and the actor improves the policy.
* Actor-critic-controller. The controller is in charge of the behavior policy, and both actor and critic learn from the interaction between the controller and the environment.

An experiment is configured using a text file that represents a tree of parameters. The main clases (nodes) are:

* SimGod (the control structure)
* World (the environment)
* Experiment (the parameters of the experiment itself)

Nodes may have children nodes, and a node's parameters depend on the parent's parameters. For example, a TD-Lambda critic does not have a Beta parameter, whereas a TDC-Lambda critic does. This hierarchy of parameters is defined in the app.xml and definitions.xml, which are expected to validate using app.xsd and definitions.xsd.

## AppXML (Badger)
This application generates batches of experiments and runs them. This module is being restructured from scratch to allow the use of XML files as input of the menu itself and as the output provided to the executable being configured (RLSimion, ControllerToVFAPolicy, ...).

## RLSimion-Lib
The main functionalities of RL-Simion are implemented in this static library (/debug/RLSimion-Lib.lib or /release/RLSimion-Lib.lib), which all the other applications are linked to.

## ControllerToVFAPolicy
This application takes a controller and the parametrization of a (possibly multi-output) VFA Policy, and outputs the policy function that approximates the controller.

## CompareControllerAndActor
This application compares a controller and an actor using a random set of states, and outputs several statistics: maximum error, minimum error, average error, RMS error, ... needs to be restructured to use the XML config files

# Main directory structure:

## /logs
The simulation logs are saved here:
* Episode logs: states, actions, rewards
* Summary logs: average reward in evaluation episodes

## /data
Value functions and policies are stored in this directory. Value functions can be output by RL-Simion, while policies can be output either by RL-Simion or ControllerToAC

## /config
Configuration files

### /config/badgers
In this directory, Badger saves the temporary configuration files to be run before starting spawning processes. Each process will use a different temporary configuration file.

## /scripts
In this directory, there are some Matlab scripts used to generate plots

## /images
For convenience, the images generated (so far by Matlab scripts) are saved here