
# NEW!! ROS ON MATLAB!

[LINK](https://www.mathworks.com/help/robotics/getting-started-with-robotics-system-toolbox.html)
Yeah so go grab a copy of matlab from:
[Temple Link](https://download.temple.edu/the_math_works/matlab.aspx?swid=1)

Then in MATLAB, goto Manage Add-Ons, search up 'Robtoics Systems Toolbox' and hit up the tutorials!







# OS:
Ubuntu/Xubuntu/Lubuntu 16.04

For a virtual machine, you may want to run Xubuntu or Lubuntu, make sure you are downloading the 16.04 versions of those distros

## Getting a Virtual Machine Up:

[Lifehacker Guide](http://lifehacker.com/5204434/the-beginners-guide-to-creating-virtual-machines-with-virtualbox)

# Software Installation
## Python Packages
Important note: DO NOT INSTALL AN AGGREGATED PYTHON PACKAGE LIKE ANACONDA. ROS will have a LOT of trouble identifying system filepaths for these libraries, and it would take a lot of time trying to reroute your ROS environmental variables. Install these packages individually:
Open Terminal, and type out these following commands:
    
    sudo apt-get install python-numpy
    sudo apt-get install python-matplotlib
    sudo apt-get install python-scipy
    sudo apt-get install ipython
## OpenCV

We forked a new wiki page for OpenCV. Check in the right hand corner of

## ROS Kinetic
Follow this [ROS Installation Guide](http://wiki.ros.org/kinetic/Installation)
Remember to perform the **desktop-full installation**

When you are finished installing, you will need to configure your work space. Follow: [Workspace Setup](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment)

Remember to source your setup.bash files (You will need to source these files anytime you open a new terminal window and you would want to perform rosrun/roslaunch commands to start up your ROS code:

    source /opt/ros/indigo/setup.bash
    source devel/setup.bash


# ROS Tutorials
Start here: [ROS Computational Graph Levels](http://wiki.ros.org/ROS/Concepts)

Check out the video version: [ROS Video Playlist](https://www.youtube.com/playlist?list=PLH-vcjgGSri0sipCweLukjPvJuoUpGchJ)


Go here [LINK](http://wiki.ros.org/ROS/Tutorials) or follow through the list:

1. Configuring your ROS environment: [ROS Tutorial 1](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment)

2. ROS Filesystem (Optional, works the same way as navigating Linux filesystem):[ROS Tutorial Optional](http://wiki.ros.org/ROS/Tutorials/NavigatingTheFilesystem)

3. Creating ROS Package: [ROS Tutorial 3](http://wiki.ros.org/ROS/Tutorials/CreatingPackage)

4. Building ROS Package: [ROS Tutorial 4](http://wiki.ros.org/ROS/Tutorials/BuildingPackages)

5. Understanding ROS Nodes (Optional): [ROS Tutorial Optional 2](http://wiki.ros.org/ROS/Tutorials/UnderstandingNodes)

6. Understanding ROS Topics (Optional): [ROS Tutorial Optional 3](http://wiki.ros.org/ROS/Tutorials/UnderstandingTopics)

7. Writing a Publisher/Subscriber in Python: [ROS Tutorial 7](http://wiki.ros.org/ROS/Tutorials/WritingPublisherSubscriber%28python%29)

8. Examining Publisher/Subscriber in Python: [ROS Tutorial 8](http://wiki.ros.org/ROS/Tutorials/ExaminingPublisherSubscriber)






