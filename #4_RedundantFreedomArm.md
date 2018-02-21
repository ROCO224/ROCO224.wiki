**Background:** A redundant manipulator has more than six degrees of freedom (DOF) which means that it has additional DOF that allow the configuration of the robot to change while it holds its end-effector in a fixed position and orientation.  Redundant robots can also fully position/orientate their tool in a given position. But while 6-axis robots can only have one posture for one given tool position, redundant robots can accommodate a given tool position under different postures. This is just like the human arm that can hold a fixed handle while moving the shoulder and elbow joints.

![](https://www.nasa.gov/sites/default/files/iss036e029140.jpg)

This is useful for example when avoiding obstacles while reaching for an object. A typical redundant manipulator has seven joints, for example three at the shoulder, one elbow joint and three at the wrist. This manipulator can move its elbow while it maintains a specific position and orientation of its end-effector. A snake robot has many more than six degrees of freedom and is often called hyper-redundant.

**Goals:** Design a robot manipulator with redundant degrees of freedom (seven or more joints).

**Constraints:** Design the robot in such a way that you have one 5 DOF section where you can easily solve for the inverse kinematics etc. Add additional DOF towards the hand (or at the base) that make the overall design redundant.