# How does it work?
SimionZoo provides two main applications for the end-user: *Badger* and the *Herd Agent* service/daemon. Experiments are designed in _Badger_, which sends them to be run by the slave machines running the _Herd Agent_ service. This means you have decide which machines will be used as slaves to actually run the experiments and which one will be used as master to design, send, monitor and analyze the results. The same machine can act as master and slave at the same time.

# Installation
Follow these steps to install SimionZoo:

1. Download the binaries [here](https://github.com/simionsoft/SimionZoo/releases/latest). It includes both Windows and Linux binaries.

2. Install the Herd Agent service in the machines you want to use to run the experiments (might be the same computer you use to design/monitor them) using either:

  * Windows x86/x64 service (`bin/HerdAgentInstaller.msi`)
  * Linux x64 daemon installer:  
    `sudo chmod 770 bin/HerdAgentInstaller-linux.sh`  
    `sudo bin/HerdAgentInstaller-linux.sh`  

    The service/daemon will start running as soon as you install them, and any time you boot the machine.

# Start running experiments
Now you can design, run and analyze experiments from the main app: *Badger*. There are two versions:
  * GUI: (`bin/Badger.exe`) _currently only for Windows x86/x64_.
    There are several tutorials in this wiki to learn how to use _Badger_:  
      * [Tutorial #0](User-Tutorial-0.-Quick-walkthrough): Quick walk-trough  
      * [Tutorial #1](User-Tutorial-1.-PID-controller-on-the-rain-car-environment): Using a PID controller on the rain-car test environment.  
      * [Tutorial #2](User-Tutorial-2.-Q-Learning-on-the-rain-car-environment): Using a Q-Learning agent on the rain-car test environment.  
      * [Tutorial #3](User-Tutorial-3.-Actor-critic-on-the-rain-car-environment): Using an Actor/Critic agent on the rain-car test environment.  

    The project files for the experiments in these tutorials can be found in `experiments/examples/tutorials`.

  * [Command-line Badger](Badger-Console---user-guide) (`bin/Badger-Console.exe`) _for Windows and Linux_.

# FAQ
## Herd Agent
### How do I start/stop the service if it's not running?
- _Windows_: `Start->cmd (as Administrator) -> net start|stop herdagent`  
- _Linux_: `sudo /etc/init.d/herd-agent-daemon start|stop`

### What ports do I have to open for the agent to be reached?
- _Windows_: The installer should add the needed rules to bypass the Windows firewall. To install the agent, just right-click in Visual Studio on _Installers/Herd Agent installer project->install_.
- _Linux_: No need to open any port. By default required ports are open.