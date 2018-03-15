This page describes the specifics of the coursework **Design and Control of Manipulators** (60% of coursework marks) for ROCO224 2017/2018. See coursework document on the DLE for official requirements for the report etc.

Follow steps below to get started:

**Step 1.** Form teams of 2-3 students (4 allowed but not preferred, will entail more substantial report etc). 

**Step 2.** Pick a team name!

**Step 3.** As a team, pick your preferred project challenge from the list below:

1. [TeleoperatedSpaceManipulator](https://github.com/ROCO224/ROCO224/wiki/%231_TeleoperatedSpaceManipulator)
2. [PickAndPlace](https://github.com/ROCO224/ROCO224/wiki/%232_PickAndPlace)
3. [TheInterchangeableEnd-Effector](https://github.com/ROCO224/ROCO224/wiki/%233_TheInterchangeableEnd-Effector)
4. [RedundantFreedomArm](https://github.com/ROCO224/ROCO224/wiki/%234_RedundantFreedomArm)
5. [CollaborativeRobots](https://github.com/ROCO224/ROCO224/wiki/%235_CollaborativeRobots)
6. [VisualServoingTrackingRobot](https://github.com/ROCO224/ROCO224/wiki/%236_VisualServoingTrackingRobot)
7. [RobotHand](https://github.com/ROCO224/ROCO224/wiki/%237_RobotHand)
8. [ParallelManipulator](https://github.com/ROCO224/ROCO224/wiki/%238_ParallelManipulator)
9. Define your own challenge. This will require you to write a document for a similar page as above for your challenge, and get approval from the module staff quickly. Email proposal to Daniel: daniel.hernandez@plymouth.ac.uk

**Step 4.** Communicate your choice by emailing Daniel: daniel.hernandez@plymouth.ac.uk with the following:
* Group name
* Group members
* Group challenge chosen

**Deadline:** Tuesday 27th of February (**updated**)

The projects are evaluated through your final report (and associated videos, repositories etc, see DLE document). Each project will be slightly different, as the challenges are quite diverse. However, we would like all projects to include the following, which should documented in the report, or in appendices to the report:

1. Develop the forward kinematics of your robot arm, in Matlab or by hand
    1. Table of DH parameters
    2. Transformation mapping end-effector to base
2. Model and simulate your robot arm with Peter Corke's Robotics Toolbox in Matlab
    1. Demonstrate equivalence of the forward kinematic solution obtained previously (e.g. same end-effector position/orientation for a given set of joint parameters)
    2. Demonstrate example use of differential kinematics on your arm (e.g. relating joint and Cartesian velocities)
    3. Demonstrate example motion planning, on a task relevant to your challenge (or similar)
3. Control your robot arm using your motion planning and/or differential kinematics (depending on challenge) in Matlab via ROS

Optional, for larger groups and/or simpler tasks: Use ROS MoveIt! for motion planning and/or inverse kinematics.

To get started with using your Dynamixel servos and ROS: https://github.com/ROCO224/ROCO224/wiki/DynamixelsWithROS