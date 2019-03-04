# Architecture
SimionZoo provides two main applications for the end-user: Badger and the Herd Agent service. Experiments are designed in Badger, which also sends them to be run by the slave machines running the Herd Agent service. This means you have decide which machines will be used as slaves to actually run the experiments and which one will be used as master to design, send, monitor and analyze the results.

# Installation
Follow these steps to install SimionZoo:

1. Download the binaries from [here](../releases/latest). It includes both Windows and Linux binaries.

2. Install the Herd Agent service in the machines you want to use to run the experiments (might be the same computer you use to design/monitor them) using either:

  * Windows x86/x64 service (`bin/HerdAgentInstaller.msi`)
  * Linux x64 daemon installer:  
    `sudo chmod 770 bin/HerdAgentInstaller-linux.sh`  
    `sudo bin/HerdAgentInstaller-linux.sh`  

    The service/daemon will start running as soon as you install them, and any time you boot the machine.

3. Design, run and analyze experiments using:
  * Badger
    * using the GUI: (`bin/Badger.exe`) _currently only for Windows x86/x64_
    * using the [Command-line Badger](Badger-Console---user-guide) (`bin/Badger-Console.exe`) _for Windows and Linux_

  There are several tutorials to learn how to use _Badger_:
  * [Tutorial #0](User-Tutorial-0.-Quick-walkthrough): Quick walk-trough
  * [Tutorial #1](User-Tutorial-1.-PID-controller-on-the-rain-car-environment): Using a controller on the rain-car test environment.
  * [Tutorial #2](User-Tutorial-2.-Q-Learning-on-the-rain-car-environment): Using a Q-Learning agent on the rain-car test environment.

# Frequently Asked Questions by users
A specific FAQ targeting end-users can be found [here](User-FAQ).


