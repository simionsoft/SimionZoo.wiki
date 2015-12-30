# RL-Simion modules:

## RL-Simion
Main application. The .exe generated is passed the name of a parameter file (.txt) and runs the experiment. Each experiment consists on an environment (with a reward function), a SimGod in charge of controlling the environment, and a parameter scheduler that updates parameters following some anhealing procedure.

The SimGod can run in any of these possible configurations:

* Actor-only. This mode is meant to be used with non-learning controllers, e.g. a PID controller
* Actor-critic. In this mode, the actor selects an action, the critic receives a reward and learns the value, and the actor improves the policy.
* Actor-critic-controller. The controller is in charge of the behavior policy, and both actor and critic learn from the interaction between the controller and the environment.

An experiment is configured using a text file that represents a tree of parameters. The main clases (nodes) are:

* SimGod (the control structure)
* World (the environment)
* Experiment (the parameters of the experiment itself)
* ParameterScheduler

Nodes may have children nodes, and a node's parameters depend on the parent's parameters. For example, a TD-Lambda critic does not have a Beta parameter, whereas a TDC-Lambda critic does. Parameter names are prefixed with the complete "path" and values are given in the same line after " : ". For example,

    SIMGOD/TYPE : ACTOR-CRITIC
    SIMGOD/ACTOR/ALGORITHM : CACLA
    SIMGOD/ACTOR/NUM_OUTPUTS : 2
    SIMGOD/ACTOR/POLICY_RBF_VARIABLES_0 : omega_r(10000-c)
    SIMGOD/ACTOR/POLICY_RBF_VARIABLES_1 : omega_r(80-c),d_omega_r(80-c),T_g(80),E_p(80-c)

Note: Anything after a comment ("//") is disregarded.

## Badger
This application generates batches of experiments and runs them. The parameters of the application are set in  Badger-parameters.txt, where several experiment files can be defined under key BADGER/EXPERIMENTS.
These experiment files use this format:

    {
     SIMGOD/ACTOR/ALGORITHM : CACLA
     {
      SIMGOD/CRITIC/ALGORITHM : TD-Lambda
     }
     {
      SIMGOD/CRITIC/ALGORITHM : True-online-TD-Lambda
     }
    }

Each node in the configuration tree represents a node with several parameters and childrens. In the previous example, an experiment would be run with a CACLA actor and a TD-Lambda critic, and another with a CACLA actor and a True-online-TD-Lambda critic. Parameters could be any of the application for which the batches are generated, or one of Badger's own changeable parameters:

* BADGER/BASE_PARAMETER_FILE : ..\config\pitch\learn.txt
This is the base configuration file. Children will inherit its parameters and overwrite them as needed.

* BADGER/EXE_FILE : ..\Release\RLSimion.exe
The application executable to be run. For example, a single experiment could first define a batch of experiments with ControllerToAC, and then some more experiments with RL-Simion.

The intermediate files are saved to /config/badgers.

## RLSimion-Lib
The main functionalities of RL-Simion are implemented in this static library (/debug/RLSimion-Lib.exe or /release/RLSimion-Lib.exe), which RL-Simion is linked to.

## ControllerToAC
This application takes a controller and an actor, and outputs the policy function (using the actor's parameters) that approximates the controller.

## CompareControllerAndActor
This application compares a controller and an actor using a random set of states, and outputs several statistics: maximum error, minimum error, average error, RMS error, ...

# Main directory structure:

## /logs
The simulation logs are saved here:
* Episode logs: states, actions, rewards
* Summary logs: average reward in evaluation episodes

## /data
Value functions and policies are stored in this directory. Value functions can be output by RL-Simion, while policies can be output either by RL-Simion or ControllerToAC

## /config
Configuration files

### /config/wind-turbine, /config/pitch, ....
Here we store the configuration files for each environment: wind-turbine, pitch-control, etc...

### /config/badgers
In this directory, Badger saves the temporary configuration files to be run before starting spawning processes. Each process will use a different temporary configuration file.

## /scripts
In this directory, there are some Matlab scripts used to generate plots

## /images
For convenience, the images generated (so far by Matlab scripts) are saved here