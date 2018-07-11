Controller consists of switches corresponding to which room, and which object. There are two rooms, with two objects in each room. The objects are a red, and green cup. The Raspberry pi on the controller translates the switches into a message which is then sent over wifi (python socket programming).

The robot raspberry pi receives the wifi instructions. The instruction is of the form 'Bedroom Red'. The robot pi then follows a pre-programmed path to the desired location. Once at the correct room, the pi takes a picture via the camera module. A transformation is employed to determine the translation required to place the robot in front of the target, and have the arm in plane and in reach of the arm.

After having placed itself in front of the target, the pi takes another picture. Another transformation is used to determine the target's height from the ground. Since the arm is in plane with the target, the arm must only achieve the required gripper height in order to grasp the object.

Having grasped the target, the robot pi maneuvers to the robot back to the home position. 
The object is then released. 

[![Presentation](https://img.youtube.com/vi/R4r8J2B06_M/0.jpg)](https://www.youtube.com/watch?v=R4r8J2B06_M)

<iframe width="560" height="315" src="https://www.youtube.com/embed/R4r8J2B06_M" frameborder="0" allow="autoplay; encrypted-media" allowfullscreen></iframe>


<iframe width="560" height="315" src="https://www.youtube.com/embed/BbUbI-8GJ5g" frameborder="0" allow="autoplay; encrypted-media" allowfullscreen></iframe>
