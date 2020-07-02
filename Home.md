# Virtual Lab for MEAM 520 Fall

This package is for the course MEAM lab virtualization.


# 1. Installation

systems requirements:
- Ubuntu 16.04 and ROS Kinetics or Ubuntu 18.04 and ROS Melodic


If it has all set up, skip to 1.4


## 1.1 If you install ubuntu on VM:

step one: download the ORACLE VM VirtualBox (there're provided some versions as Windows, OS, Linux)
[download VM here](https://www.virtualbox.org/wiki/Downloads)    


step two: choose one of the methods

1. follow this guide to build from scratches : [Create the VM for Ubuntu](https://github.com/yuwei-wu/meam520_sim/wiki/Create-the-VM-for-Ubuntu)

2. or directly download the Virtual Image

The ROS has been install in the image, and you can skip the left installation



## 1.2 Set up the ROS

Open a Terminal window (press Ctrl-Alt-T, or right-click, find \Open Terminal"), then follow this official guide: [Installation of ROS](http://wiki.ros.org/ROS/Installation)

**If your systems is ubuntu 16.04, use Kinetics, if 18.04, then choose the Melodic.**


## 1.3 Add additional dependence

If you just install ubuntu, there are some packages needed to run the code.

read more about ROS controller: http://wiki.ros.org/ros_control


```
sudo apt install git ros-melodic-ros-control ros-melodic-ros-controllers

```


## 1.4 Create the workspace


ROS tutorial here: [Creating a workspace for catkin](http://wiki.ros.org/catkin/Tutorials/create_a_workspace)

```
mkdir lynx_ws/src
cd lynx_ws/src
git clone https://github.com/yuwei-wu/meam520_sim.git
cd ..
catkin_make
```

remember to source each time as: 
```
source devel/setup.bash
```
or add path in .bashrc file
```
source /home/wyw/yuwei_ws/devel/setup.bash
```

## 1.5 Clone ths repo in the /src directory of your workspace

in the terminal:

```
git clone https://github.com/yuwei-wu/Motion-Planning-for-Lynx.git

```
then:

```
cd ..
catkin_make
```





# 2. Usage


```
roslaunch lynx_gazebo lynx_gazebo.launch
```






# Interact with Matlab


[Tutorials here](https://www.mathworks.com/help/ros/ug/get-started-with-ros.html)