# RL-Simion modules:

## RL-Simion
Main application. The .exe generated is passed the name of 

## Badger
## ControllerToAC
## CompareControllerAndActor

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