# Prerrequisites
* We strongly recommend doing [Tutorial #1](User-Tutorial-1.-PID-controller-on-the-rain-car-environment) beforing this.

# Objectives
We will work on the same environment we used in the last tutorial, the rain-car problem, and we will configure a Q-Learning learner (finally, some Reinforcement Learning!) to learn the control of the car. Some of the things we will review in this tutorial are:
* Linear state-action feature maps
* Experience replay
* More report analysis tools

# Tutorial
A [Q-Learning](https://en.wikipedia.org/wiki/Q-learning) agent learns a function _Q(s,a)_ which represents the _value_ of taking action _a_ being in state _s_: the rewards we expect to receive after taking action _a_ if we choose the best action thereafter. To learn a good estimation of _Q(s,a)_ the agent must try to take all possible actions in all possible states during learning (_exploration_). In evaluation, though, the agent will take in every state _s_ the action with the highest value _Q(s,a)_ (_exploitaition_).

## Design the experiment
Run _Badger_ and create a new experiment in the _Editor_ tab. We will leave the default _Log_ parameters and set the _World_ parameters exactly as in [Tutorial #1](User-Tutorial-1.-PID-controller-on-the-rain-car-environment). Since the default _Log_ parameters are `Log-Evaluation-Episodes = true` and `Log-Training-Episodes = false`, only evaluation episodes will be available for analysis after the experiment. Next, we will set the _Experiment_ parameters.

### Experiment
There is one main difference with respect to the previous tutorial: we are using Reinforcement Learning, so that means we will have to make the agent train on the task for some time:
* `Num-Episodes = 100`
* `Eval-Freq = 10`
* `Episode-Length = 60`
These totally arbitrary settings mean that the agent will train for `100` episodes, each of them `60s` long. Every `10` episodes, the agent will be evaluated (no explorations).

### SimGod
We will ignore the following parameters: `Target-Function-Update-Freq`, `Gamma`, `Freeze-Target-Function` and `Use-Importance-Weights`.

We will start setting the parameters of the _State-Feature-Map_. This defines the way in which the state variables (continuous values) are mapped to features in the Q-function being learned. First, we decide which state variables will be used as input of the function learned by the agent. Basically, we have to answer the question: on which variables should the policy depend? The state variables in the rain-car problem are: `position`, `acceleration` and `position-deviation`. The first variable represents the position of the car as an absolute value, whereas the last represents the relative position of the car with respect to the goal position under the tree. We can choose any of them, and also `acceleration`. Intuitively, the output of the control algorithm should depend on the current acceleration, which means it also should be an input to the function.

We leave the default value `Num-Features-Per-Dimension = 20` and select `Type = Discrete-Grid`. This means that the continuous value of the variable will be discretized as `20` boxes that will be uniformly distributed in the value range of the state variable. There are currently two other feature maps: [Gaussian Radial Basis functions](https://en.wikipedia.org/wiki/Radial_basis_function) (the world _Gaussian_ should be part of the name), and [Tile-coding](http://www.incompleteideas.net/book/8/node6.html).

For the _Action-Feature-Map_, we must select the only action defined in the rain-car environment: the `acceleration`. We will use the same configuration as for the _State-Feature-Map_: a discrete grid with `20` features per-dimension.

Next, we will enable the _Experience-Replay_ technique with the default parameters: `Buffer-Size = 1000` and `Update-Batch-Size = 10`. This means that experience tuples `<s,a,s_p,r>` will be stored in a buffer with room for `1000` tuples (once full, they will be replaced randomly). Every control step, after executing the action selected by the agent _a_, the agent will learn from the last experience tuple and also from `10` randomly selected tuples from the buffer. This technique has become very popular because it makes learning more stable by breaking down temporal correlation.

The result should look like this:

![Sim God parameters](https://i.imgur.com/VG2q8M3.png)

### Simions
We will select a unique _Simion_ of type `Q-Learning`.

Next, we must set the action selection policy. This is the algorithm by which the agent decides which action to take based on the current estimate of _Q(s,a)_:
* Epsilon-Greedy: the most popular action selection policy. Every time-step, the agent selects with probability U+025B a random action and with probability 1-U+025B the action with the highest estimated _Q(s,a)_ (greedy selection).
* [Soft-Max policy](https://en.wikipedia.org/wiki/Softmax_function): actions with higher values are selected with higher probability, and a `temperature` parameter controls how the probability distribution is shaped.
* Greedy-Q-Plus-Noise: any of the noise signals used by continuous-output learners is added to the action selected by greedy selection.

We will select `Epsilon-Greedy` with a `Constant` value of `0.3` (arbitrary number). We will disable E-Traces (this is a technique that conflicts with _Experience-Replay_ and commonly believed to yield worse results) and a constant `Alpha = 0.01`.

Some of the most important parameters used in Reinforcement Learning are given totally arbitrary values. To increase the chance of success, it's best to run several parameter configurations at once, especially if we have computing resources available. Linear RL algorithms (those not using Neural Networks) run on a single-threaded application, so that means that, even if we are working with a single machine, we can run an experimental unit per CPU core with no performance penalty.

We will fork two parameters: `Epsilon` (values `0.1`, `0.2` and `0.3`), and `Alpha` (values `0.001`, `0.005` and `0.01`). The number beside the experiment's name now should be showing that the experiment will produce `9` experimental units (two parameters forked with three values each: `3*3= 9`)

![Q-Learning forked parameters](https://i.imgur.com/m8CYqQ1.png)

## Run the experiment
Just click _Launch_, save the experiment batch, select the Herd Agents you want to use, and click _Play_. Depending on the number of Herd Agents selected and the number of CPU cores each has, the experiment will produce a different number of jobs, each with a potentially different number of tasks. Once finished, press the _Reports_ button (![Badger reports button](https://i.imgur.com/HUiiXkg.png)).

## Analyse the results
### Select the best experimental unit
In the _Variable selection_ window, choose `reward/r` with `Evaluation averages`. This will produce one track for each experimental unit in which each point represents a value in a different evaluation episode of the experimental unit.

![Badger - Reports - All Evaluation Averages](https://i.imgur.com/3pTgzen.png)

