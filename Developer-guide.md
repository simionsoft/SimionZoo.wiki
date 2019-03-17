# Main apps
These are the main apps in this project:
- [[Badger]]: C# GUI app that allows the user to design, run and analyze experiments.
- [[Herd Agent]]: C# service/daemon process that is installed in the slave machines to receive job requests, run them and return the results.
- [[RLSimion]]: C++ executable that does the actual simulation and Reinforcement Learning process. As input, it receives an XML file with the parameters of the experiment. As output, it generates log files and, if asked to, visualizes the experiment in real time.

The diagram below shows a simplified view of the experiment execution process:

![Distributed execution diagram](https://i.imgur.com/2FqP4oR.png)

# How do I compile and adapt the code?
First, we suggest you follow [[this guide|Compiling-the-source-code]] to setup the development environment. Once you check that everything is compiling fine, you can start by taking a look at RLSimion's [API Reference](https://github.com/simionsoft/SimionZoo/blob/master/docs/RLSimion.md). There you will find the documentation of the most important classes involved and the methods.

# How do I create a new simulation environment (_World_)?
You must implement a subclass from base class `DynamicModel` (`worlds/world.h`) that implements the following methods:
- `constructor(ConfigNode* pParameters)`: used to construct and initialize the world.
  - *State variables* are defined by calling `addStateVariable(NAME, UNITS, MIN_VALUE, MAX_VALUE, CIRCULAR);`, where `NAME` is the name of the state variable, `UNITS` is the units in which the value of the variable is expressed, the range of values is given by `[MIN_VALUE, MAX_VALUE]` (_Note: use literal values so that the parser can parse them_), and `CIRCULAR` is a boolean that indicates whether it's a circular type of variable, such as angles (`false` if not given).
  - *Action variables* are similarly defined calling `addActionVariable(NAME, UNITS, MIN_VALUE, MAX_VALUE);`
  - Parameter templates in `parameters.h` can be used so that they can be configured from Badger at design time.
  - To inform the code parser that this class implements a world, the following macro should be included: `METADATA("World", WORLD-NAME);`, where WORLD-NAME is the name given to the world (shown in the GUI).
- `void reset(State *s);`: called at the beginning of an episode to initialize the world. State variables in _s_ can be randomly initialized or reset to some initial state of the system.
- `void executeAction(State *s, const Action *a, double dt);`: called each time-step to calculate the next state of the simulated environment. _s_ is the current state and _a_ the action currently being executed, and this method must update _s_ with the resulting state, _dt_ seconds after the current.

You also need to add the new subclass in the factory method DynamicWorld::getInstance (more about this [here](RLSimion)).

We recommend you take one of the existing worlds (i.e. `worlds/underwater-vehicle.cpp`) as a reference.

# How do I create a new agent/controller (_Simion_)?
You must implement a subclass of `Simion` (`simion.h`) that implements the following abstract methods:
- `double selectAction(const State* s, Action* a);`. This is called every time-step so that the agent selects an action to execute. _s_ is the current state and the output action should be set to _a_ (the agent may give value only to a subset of the action variables). This method should return the probability by which the action was selected (currently ignored).
- `double update(const State* s, const Action* a, const State* s_p, double r, double probability);`. This method is called to let the agent learn from an experience tuple `<s,a,s_p,r>` (probability should be ignored). It might be called more than once per time-step if _Experience-Replay_ is being used.

You also need to add the new subclass in the factory method Simion::getInstance (more about this [here](RLSimion)).

# Will my changes to the code work with Linux and Windows?
Since there is a different Visual Studio project for each target platform, new source files should be added to both projects to get the same features in both platforms.