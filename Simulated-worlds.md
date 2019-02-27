# List of available worlds for simulation
## Classic problems
- _Mountain car_: classical problem in the control literature. The car must be driven to the top of a hill
- _Swing-up pendulum_: another classical control problem in which the goal is to swing the pendulum until it stands up
- _Double pendulum_: similar problem with two pendulums
- _Balancing pole_: a car beneath a pole must be driven without allowing the pole to fall
## Benchmark
- _Underwater vehicle_: an underwater vehicle must be controlled to follow the setpoint
- _Rain car_: simple test environment in which the goal is to drive a car underneath a tree as fast as possible
- _Pitch control_: it simulates the pitching control of an airplane that must follow a setpoint
- _Robot control_: a robot must be driven toward the goal position
## Bullet3-based
- _Push-box 1_: one robot push a box toward the goal position
- _Push-box 2_: two robots push a box toward the goal position
- _Pull-box 1_: one robot linked to a box pull the box toward the goal position
- _Pull-box 2_: two robots linked to a box by a rope pull the box toward the goal position
## Variable-Speed Wind-turbines
- _Wind-turbine_: a 2-mass model of a Variable-Speed Wind Turbine in which the agent controls the blade pitch and the generator's torque to keep the generated electrical power as close as possible to the nominal value
- _FAST Wind-turbine_: realistic model that simulates a Variable-Speed Wind Turbine using [OpenFAST](https://github.com/OpenFAST/openfast)

# Visualizations
All the worlds feature visualizations that use a built-in minimal OpenGL graphical engine. The XML files that define the visualization for each world can be located in `/config/scenes/`. Examples of these visualizations:

## Mountain-car
![Mountain-car visualization](https://i.imgur.com/DHEjnJO.png)

## Pitch-control
![Pitch-control visualization](https://i.imgur.com/R42oyJO.png)

## Pull-box 1
![Pull-box 1 visualization](https://i.imgur.com/MHZ754O.png)

