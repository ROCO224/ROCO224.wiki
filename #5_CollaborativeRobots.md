**Background:** A collaborative robot (alos, cobot or co-robot) is a robot intended to physically interact with humans in a shared workspace. This is in contrast with other robots, designed to operate autonomously or with limited guidance, which is what most industrial robots were up until the decade of the 2010s.

According the international standards ISO 10218 part 1 and part 2, there are four types of collaborative features for robots:
* Safety Monitored Stop
* Hand Guiding
* Speed and Separation Monitoring 
* Power and Force Limiting

![Hand guiding collaborative robots. Image: What Does Collaborative Robot Mean ? blog](https://blog.robotiq.com/hs-fs/hub/13401/file-372791642-jpg/images/1-Robotiq_Kinetiq_robotic-welding-0ct2013-8944.jpg?t=1518696996309)
![Force limiting collaborative robots. Image: What Does Collaborative Robot Mean ? blog](https://blog.robotiq.com/hs-fs/hubfs/628x-1.jpg?t=1518696996309&width=341&name=628x-1.jpg)

Some examples of force limited robots models: Universal Robots (UR3, UR5, UR10), Rethink Robotics (Baxter, Sawyer), KUKA (LBR iiwa), ABB (Yumi), F&P Robotics, Fanuc (CR-35iA)
Read [What Does Collaborative Robot Mean ?](https://blog.robotiq.com/what-does-collaborative-robot-mean)


**Goals:** Design a robot manipulator for collaborative work with humans, on a simplified task (this is complex stuff!). 

**Constraints:** Use simple and cheap sensors, that do not add drastically to cost nor complexity of arm. For example, you could include a simple pressure sensor in the hand of your robot arm to enable it to sense the force acting on an object held, and respond accordingly (in one direction at least). Or, add a button near the end-effector that switches the robot into a trajectory-recording mode.