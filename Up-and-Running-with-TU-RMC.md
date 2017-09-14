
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
Run this in terminal:
    sudo apt-get install libopencv-dev python-opencv

and if necessary, build OpenCV3: http://docs.opencv.org/3.0-beta/doc/tutorials/introduction/linux_install/linux_install.html

You wanted tutorials?
PyImageSearch is a goto here:
1. [Distance to a beacon](http://www.pyimagesearch.com/2015/01/19/find-distance-camera-objectmarker-using-python-opencv/)
2. [Identify Shapes](http://www.pyimagesearch.com/2016/02/08/opencv-shape-detection/)
3. [Identify Cats with some machine learning](http://www.pyimagesearch.com/2016/06/20/detecting-cats-in-images-with-opencv/)
4. [Detect People](http://www.pyimagesearch.com/2015/11/09/pedestrian-detection-opencv/)
5. [Calibrate a Camera](http://opencv-python-tutroals.readthedocs.io/en/latest/py_tutorials/py_calib3d/py_calibration/py_calibration.html)

## ROS Kinetic
Follow this [ROS Installation Guide](http://wiki.ros.org/kinetic/Installation)
Remember to perform the **desktop-full installation**

When you are finished installing, you will need to configure your work space. Follow: [Workspace Setup](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment)

Remember to source your setup.bash files (You will need to source these files anytime you open a new terminal window and you would want to perform rosrun/roslaunch commands to start up your ROS code:

    source /opt/ros/indigo/setup.bash
    source devel/setup.bash
# Getting OpenCV working with ROS
**NOTE: YOU MAY WANT TO DO SOME ROS TUTORIALS BEFORE YOU JUMP INTO DOING THIS**
You'll need to download TWO packages to add into your catkin_ws src package folder:
https://github.com/ethz-asl/opencv2_catkin (Download as a ZIP, extract and place into catkin_ws/src

https://github.com/catkin/catkin_simple (Download as a ZIP, extract and place into catkin_ws/src

Now when you create a package that you will use with your OpenCV code you will need to edit the CMakeLists file to show/find packages for opencv2_catkin:

    find_package(catkin REQUIRED COMPONENTS
      rospy
      opencv2_catkin
    )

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






