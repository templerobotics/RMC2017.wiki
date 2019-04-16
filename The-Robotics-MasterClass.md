# Welcome!
Here are some resources to get you started in the world of robotics engineering. The resources posted here are aimed for software, electrical, controls, systems, and mechanical engineers. In an ideal situation, you should have some level of mastery over all of these topics as a robotic - but work through the topics that interest you and just remember to just jump in and start building as that is the best way to learn. 

If you have any tutorials or resources you want added on here just @ and post on Slack and we can append them.

***

To those working on software (CS, EE, CE, etc.) here's a hot tip: Learn general concepts posted here first; THEN learn ROS (Robot Operating System). Yes, the entire stack for RMC uses ROS, but just know that ROS is a large framework; and it does take a while to learn. The best way we get our engineers contributing to our projects is getting them on hands-on experience as fast as possible. So being able to have a mastery over programming, hardware, control systems, etc. really makes the process of learning ROS easier. 

***
# Introduction

If you're new to Temple Robotics, you may or may not have heard of the [NASA Robotic Mining Competition](https://www.nasa.gov/offices/education/centers/kennedy/technology/nasarmc.html). While we do other small side-projects throughout the semester, our participation in the Robot Mining Competition is our flagship project. As a member of the  team, you will be assisting in developing the software to drive our mining robot. We already have a large repository of [existing code](https://gitlab.com/templerobotics) that we will be building upon as we further develop the robot's software.

In order to contribute and test code, you will need to install and learn a few different software tools. In addition to being crucial to development for TURMC, many of these tools are widely used throughout industry and research.

# Software Requirements/Version Control

For software engineers: Our RMC software stack is built on-top of Ubuntu Version 16.04 (For both our SBC's (Raspberry Pi) and our onboard computers (Intel NUC), as well as our basestation manual control computer). You can follow this [tutorial](https://github.com/templerobotics/main/wiki/Ubuntu-Installation) to getting started with installing it on your machine. 

Note that it's not necessary to get Linux going on your machine in order to contribute to this project. If you're writing code for a microcontroller or MATLAB (Or Python/C++ with the appropriate libraries) for example you're welcomed to work in your own development environment. A lot of the libraries we use are native to Linux, as well as our build systems. 

We are working on ROS Kinetic Kame which requires Python 2.7 and C++ 11. Our version control follows the REP3 standards, you can read more about that [here](http://www.ros.org/reps/rep-0003.html#kinetic-kame-may-2016-may-2021)

The version of ROS determines the disto we use for Linux as well as the version of our software development languages. 

# General Programming:

[Introduction to Computer Science](https://www.edx.org/course/cs50s-introduction-to-computer-science)

[Solving problems using code](https://www.codingame.com)

# Computer Vision

We use OpenCV3 for all of our computer vision needs on the team. You can follow this [tutorial](https://github.com/templerobotics/main/wiki/Installing-OpenCV) to install OpenCV (Tutorial of for Linux only, if you need OpenCV on your specific operating system post on Slack). The link also contains some great starter tutorials to get a handle of the tools the OpenCV library provides.

# Telecomm

You can follow this [tutorial](https://github.com/templerobotics/main/wiki/Networking-Tutorials) to learn the software tools we use for our telecommunications stack (Networking, sending data between computers, etc.)

# Control Systems

ROS is generally used for our upper-level decision making and control systems. When you get down to real-time hardware however, ROS will not keep up. This is where control system design comes in. Whether you're an EE, CS, or ME control system design and the modeling principles that follow it will show up a lot throughout your engineering career. Here are some tutorials to help you get a handle:

This is a great pdf that goes over the entire span of modeling, simulation, and control (From classical to modern) systems. It's written for high schoolers:
[Control System Master Guide](https://file.tavsys.net/control/state-space-guide.pdf)

Brian Douglas posts some great Khan Academy-like tutorials on classical control theory and design techniques
[Brian Douglas Control Tutorials](https://www.youtube.com/channel/UCq0imsn84ShAe9PBOFnoIrg)

If you have a better handle on Linear Algebra and Differential Equations you can check out this playlist for modern control fundamentals:
[Control BootCamp](https://www.youtube.com/playlist?list=PLMrJAkhIeNNR20Mz-VpzgfQs5zrYi085m)

This website is a great resource that takes you through various problems, shows you how to model them with mechanics/differential equations, and design controllers/implement them using MATLAB/Simulink. This website is great because it also shows you how to design controllers using both classical and modern techniques:
[Control Examples](http://ctms.engin.umich.edu/CTMS/index.php?example=Introduction&section=SystemModeling)

This website also has hardware examples on Arduino:
[Hardware Examples](http://ctms.engin.umich.edu/CTMS/index.php?aux=Index_Activities)

Here are two videos that take you through control of a line following robot:
[Line Following](https://www.youtube.com/watch?v=Fjdmg8TjV74)

And MATLAB tech talks (By Brian Douglas again):
[More Brian Douglas](https://www.mathworks.com/videos/control-systems-in-practice-part-1-what-control-systems-engineers-do-1534488209151.html)

# Electronics

[Simulating Arduino Circuits at Home](https://github.com/templerobotics/main/wiki/TinkerCAD-Virtual-Circuits-(Arduino-Simulator))

[Brushed vs Brushless DC Motors](https://www.youtube.com/watch?v=Sbxd8vY_j3o)

[Soldering/Splicing](https://www.youtube.com/watch?v=w4acHT1coc4)

[Moar Soldering](https://www.youtube.com/watch?v=Q9G9gaokqvM)

[Multimeter Basics](https://www.youtube.com/watch?v=LTv62BPC8nA)

[Circuits Playlist](https://www.youtube.com/playlist?list=PLah6faXAgguOeMUIxS22ZU4w5nDvCl5gs)

[Buck Converters/Current Limiters](https://www.youtube.com/watch?v=8uoo5pAeWZI)

[Learn Arduino in 15 Minutes](https://www.youtube.com/watch?v=nL34zDTPkcs)

[Dr. H's High School Robotics Camp Guides](https://sites.google.com/a/temple.edu/temple-robotics-camp/)

[Arduino Tutorials](https://www.arduino.cc/en/Tutorial/HomePage)

[Servo Control with Raspberry Pi](http://www.instructables.com/id/Servo-Motor-Control-With-Raspberry-Pi/)

# Kinematics, Dynamics, Localization, and other Robotics topics

[Robot Localization](https://www.youtube.com/watch?v=31xZhj2uPr4)

[Bayes' Theorem](https://www.youtube.com/watch?v=sA5wv56qYc0)

[ROS Localization Package](http://docs.ros.org/lunar/api/robot_localization/html/index.html)

[Occupancy Grids](https://en.wikipedia.org/wiki/Occupancy_grid_mapping)

[Calculate Robot's Forward Kinematics](http://blog.robotiq.com/how-to-calculate-a-robots-forward-kinematics-in-5-easy-steps)

[More About Robot Kinematics](http://www.southampton.ac.uk/~rmc1/robotics/arkinematics.htm)

[Basic PathFinding](http://theory.stanford.edu/~amitp/GameProgramming/AStarComparison.html)

[Basic PathTracking](https://www.mathworks.com/help/robotics/ug/pure-pursuit-controller.html)

[Arm Robot Kinematics and Joints](http://www.coppeliarobotics.com/helpFiles/en/jointDescription.htm)

# ROS Tutorials

## ROS Kinetic
Follow this [ROS Installation Guide](http://wiki.ros.org/kinetic/Installation)
Remember to perform the **desktop-full installation**

When you are finished installing, you will need to configure your work space. Follow: [Workspace Setup](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment)

Remember to source your setup.bash files (You will need to source these files anytime you open a new terminal window and you would want to perform rosrun/roslaunch commands to start up your ROS code:

    source /opt/ros/kinetic/setup.bash
    source devel/setup.bash


# ROS Tutorials
Start here: [ROS Computational Graph Levels](http://wiki.ros.org/ROS/Concepts)

Check out the video version: [ROS Video Playlist](https://www.youtube.com/playlist?list=PLH-vcjgGSri0sipCweLukjPvJuoUpGchJ)

The Construct is a great Youtube channel that has a ton of material on ROS and its features: [The Construct Playlist](https://www.youtube.com/watch?v=DBFYZRMLr70&list=PLK0b4e05LnzZWg_7QrIQWyvSPX2WN2ncc)

Go here [LINK](http://wiki.ros.org/ROS/Tutorials) or follow through the list:

1. Configuring your ROS environment: [ROS Tutorial 1](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment)

2. ROS Filesystem (Optional, works the same way as navigating Linux filesystem):[ROS Tutorial Optional](http://wiki.ros.org/ROS/Tutorials/NavigatingTheFilesystem)

3. Creating ROS Package: [ROS Tutorial 3](http://wiki.ros.org/ROS/Tutorials/CreatingPackage)

4. Building ROS Package: [ROS Tutorial 4](http://wiki.ros.org/ROS/Tutorials/BuildingPackages)

5. Understanding ROS Nodes (Optional): [ROS Tutorial Optional 2](http://wiki.ros.org/ROS/Tutorials/UnderstandingNodes)

6. Understanding ROS Topics (Optional): [ROS Tutorial Optional 3](http://wiki.ros.org/ROS/Tutorials/UnderstandingTopics)

7. Writing a Publisher/Subscriber in Python: [ROS Tutorial 7](http://wiki.ros.org/ROS/Tutorials/WritingPublisherSubscriber%28python%29)

8. Examining Publisher/Subscriber in Python: [ROS Tutorial 8](http://wiki.ros.org/ROS/Tutorials/ExaminingPublisherSubscriber)

And MooresRobots is a good place to sort of combine everything you know about robotics (Control systems, ROS, hardware):
[MooresRobots](http://moorerobots.com/blog)

