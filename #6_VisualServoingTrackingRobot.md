**Background:**  Visual Servoing is, in essence, a method for robot control where the sensor used is a camera (visual sensor). 

There are two fundamental configurations of the robot end-effector (hand) and the camera:
* Eye-in-hand, or end-point open-loop control, where the camera is attached to the moving hand and observing the relative position of the target.
* Eye-to-hand, or end-point closed-loop control, where the camera is fixed in the world and observing the target and the motion of the hand.

Visual Servoing control techniques are broadly classified into the following types:
* Image-based (IBVS)
* Position/pose-based (PBVS)
* Hybrid approach

Check: 
* [Visual servo control, Part I: Basic approaches.](http://www.irisa.fr/lagadic/publi/publi/Chaumette06a-eng.html)
* [Visual servo control, Part II: Basic approaches.](http://www.irisa.fr/lagadic/publi/publi/Chaumette07a-eng.html)
* [A tutorial on visual servo control.](http://ieeexplore.ieee.org/document/538972/)

**Goal:** Your goal is to design and construct a robot and system that can be controlled to track a recognizable object (a face, a ball, a toy, etc.) and follow it around while it is in view of the camera (perhaps grasp as well?). Your robot arm should be designed to support this, with a suitable configuration of DOF, and a suitable workspace.

**Constraints:** Assume you only have access to a simple web cameras, and that your vision algorithms will be as basic as possible (focus is on designing and controlling the robot arm). For example tracking red objects only.