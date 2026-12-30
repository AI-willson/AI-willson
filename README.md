### Han Ai

I'm an undergraduate in Electronic Information Engineering
(Class of 2028). My work spans computer vision, robotics and
control, and electronic design automation.

#### Research

- **Computer vision.** Lightweight detection and counting of
  densely planted flax seedlings, with a focus on duplicate
  detections and error cancellation.
- **Robotic manipulation.** Contact selection and motion control
  for pushing objects with unknown center-of-mass offsets,
  evaluated in Pymunk and MuJoCo.
- **ECG screening.** Cross-hospital evaluation of single-lead
  ECG screening under fixed human-review budgets.
- **Formal methods.** Contributed to the formalization of
  stochastic Chomp winning-probability recurrences in Lean 4.

#### Open-source repositories

- [**ros-cruise-control**](https://github.com/AI-willson/ros-cruise-control)
  — C++ navigation plugins for an omnidirectional robot running
  ROS 1 Melodic, including goal-region planning, swept-footprint
  collision checks and blocked-passage replanning.  
  [Navigation guide](https://github.com/AI-willson/ros-cruise-control/blob/main/src/cruise_control/README.md)
  · [Ceres solver notes](https://github.com/AI-willson/ros-cruise-control/blob/main/src/cruise_slam_solver/UPSTREAM.md)

- [**yosys-pmux-opt**](https://github.com/AI-willson/yosys-pmux-opt)
  — A C++ RTL optimization pass for Yosys with `$pmux` column
  merging, priority-chain rewriting and arithmetic sharing.
  Includes a `synth_intel` integration patch, Cyclone IV
  benchmarks and EQY equivalence checks.  
  [Pass source](https://github.com/AI-willson/yosys-pmux-opt/blob/main/src/pmux_opt.cc)
  · [Recorded results](https://github.com/AI-willson/yosys-pmux-opt#recorded-results)
