# Introduction
This app allows us to:
  - Design an experiment, possibly giving several values to the same parameter
  - Send an experiment for execution to the slave machines in the same subnet while we monitor the evolution of the experiment
  - Analyze the results generating plots and statistics
  - Visualize the experiments and the evolution of the functions learned by the agents either:
    - in real-time (local execution)
    - off-line (after concluding the experiments)

# Tutorial
Badger has three tabs: Editor, Monitor and Reports. In this tutorial we will take a quick look at them.

## Editor
In this tab we can open, edit, save experiments, and even run them locally. We will load an existing experiment:  

`experiments/examples/uv-cacla-pid.simion.proj` (there are several other examples in this folder)  

We can now view and edit the parameters of the experiment. We can see that the selected world is _Underwater-vehicle_ and a _(9)_ beside the name of the project (_uv-cacla-pid_). This number represents the number of different combinations of parameters. This example will require running 9 experimental units.

![Badger - Experiment Editor](https://i.imgur.com/cOz6qFu.png)

If we scroll down a bit we can see three parameters that have been _forked_ (given more than one value):

![Badger - Experiment Editor ii - fork](https://i.imgur.com/ohuU0G3.png)

These three parameters have been given three different values each, thus resulting in _3*3=9_ parameter combinations, or 9 experimental units.

We can more values to any of these forked parameters, remove some, fork other parameters (_Right-click->Fork_) or unfork them (_Right-click->Unfork_).

Once we are happy with our settings, we can either:
  - run the complete experiment using the available Herd Agents (_Launch_)
  - run one experimental unit locally and visualize it (_Play_ beside the name of the experiment)

In this tutorial, we will do the former. First, the experiment will 3 forks and 3 values each will saved as a _experiment batch_ (where we select) that is basically a file referencing 9 experimental units (with no forked parameters). All these experimental units are stored in a folder with the same name as the experiment batch. Next, Badger will switch to the Monitor tab.

## Monitor
In this tab, we can view the Herd Agents detected on our own subnet, view their capabilities (OS, #Cores, CUDA support…) and select those we want to use. If we came to this tab after pressing _Launch_ in the Editor tab, the experiment batch will already be selected and loaded, but we can also load an existing experiment batch.

![Badger - Experiment Monitor i](https://i.imgur.com/Ckgw1C2.png)

Once an experiment batch has been loaded, it can be run by pressing the _Play_ button. Experimental units will be grouped in jobs that will be sent to Herd Agents depending on the number of cores. Badger will select the appropriate binaries to Herd Agents depending on the OS: Linux-64, Win-64 or Win-32. 