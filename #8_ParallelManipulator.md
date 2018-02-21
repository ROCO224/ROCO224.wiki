**Background:** Parallel manipulators use multiple serial manipulators (the ones we cover in this module) together to achieve movement for a platform, for example a flight simulator. Examples include Stewart platforms, and Delta-arm 3D printers, see below. That is, multiple serial chains work together to achieve movement of the platform.

![](https://upload.wikimedia.org/wikipedia/commons/6/66/Sketchy%2C_portrait-drawing_delta_robot.jpg)

![](https://upload.wikimedia.org/wikipedia/commons/3/38/Simulator-flight-compartment.jpeg)

**Goals:** Design a parallel manipulator that consists of 2 serial chains, each of 4 DOF, enabling at least full positional control of the end-effector.

**Constraints:** Pick a suitable task for such a manipulator, for example one where a compact robot is needed to lift a heavy load, perhaps hanging down? Assume you have revolute joints only, as using Dynamixels(?)