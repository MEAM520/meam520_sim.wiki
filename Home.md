# Environment Set up


systems requirements:
- Ubuntu 16.04 and ROS Kinetics or Ubuntu 18.04 and ROS Melodic


## 1. Set up the VM 

(If you have done, or your computer have Ubuntu systems, skip it)    


### 1.1 Download the ORACLE VM VirtualBox 

There're provided some versions as Windows, OS, Linux, [Download VM here](https://www.virtualbox.org/wiki/Downloads)    


### 1.2 Choose one of the methods

1. follow this guide to build from scratches : [Create the VM for Ubuntu](https://github.com/yuwei-wu/meam520_sim/wiki/Create-the-VM-for-Ubuntu)

2. or directly download the Virtual Image

The ROS has been install in the image, and you can skip the ROS set up and git clone.


## 2. Set up the ROS

### 2.1 Install ROS 

Follow this official guide: [Installation of ROS](http://wiki.ros.org/ROS/Installation)

**If your system is ubuntu 16.04, use Kinetics, if 18.04, then choose the Melodic.**


### 2.2 Add additional dependence

There are some packages needed to run the code.

read more about ROS controller: http://wiki.ros.org/ros_control


```
sudo apt install git ros-melodic-ros-control ros-melodic-ros-controllers

```


### 2.3 Create the workspace


ROS tutorial here: [Creating a workspace for catkin](http://wiki.ros.org/catkin/Tutorials/create_a_workspace)

for example, as the workspace named lynx_ws: 

```
$ mkdir -p ~/lynx_ws/src
$ cd ~/lynx_ws/
$ catkin_make
```

remember to source every time you want to launch it in a new window as: 
```
$ source devel/setup.bash
```
or you can add sourcing to your .bashrc file
```
$ echo "source ~/lynx_ws/devel/setup.bash" >> ~/.bashrc
$ source ~/.bashrc
```


## 3 clone this repo in the src of your workspace

```
$ git clone https://github.com/yuwei-wu/meam520_sim.git
$ cd ..
$ catkin_make
```