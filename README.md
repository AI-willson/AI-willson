# Han Ai

I work on mobile robot navigation with ROS 1 and RTL optimization
with Yosys. My research interests also include computer vision
and reproducible research software.

## Selected projects

### [ros-cruise-control](https://github.com/AI-willson/ros-cruise-control)

C++ navigation plugins for a rectangular omnidirectional robot
running ROS 1 Melodic.

When a target pose is obstructed, the planner searches for a
reachable alternative within the original goal tolerance.
The local controller checks the area swept by the robot during
motion and braking.

[Planning and avoidance](https://github.com/AI-willson/ros-cruise-control/blob/main/src/cruise_control/README.md#planning-and-avoidance)
· [Laser scan replay](https://github.com/AI-willson/ros-cruise-control/blob/main/src/cruise_control/README.md#ros-tests)

### [yosys-pmux-opt](https://github.com/AI-willson/yosys-pmux-opt)

A C++ RTL optimization pass integrated into the Yosys
`synth_intel` flow through a source patch.

The pass merges identical `$pmux` columns, rewrites eligible
priority chains and shares arithmetic units across branches.
The repository includes nine RTL benchmarks and scripts for
logic utilization measurements and equivalence checking.

[Implementation](https://github.com/AI-willson/yosys-pmux-opt/blob/main/src/pmux_opt.cc)
· [Equivalence tests](https://github.com/AI-willson/yosys-pmux-opt/blob/main/tests/test_generated_equivalence.py)
· [Experimental results](https://github.com/AI-willson/yosys-pmux-opt#recorded-results)
