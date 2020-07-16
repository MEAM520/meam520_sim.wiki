You can run your Matlab code in your own operating systems(MAC or Win), while running the ROS systems in the virtual machine. There are the guidance: 


#### step one: keep these two systems in the shared network, get both hostname and IP.

in Ubunut, simply run:
```
$ hostname
```
to get name, while run:
```
ifconfig -a 
```
to get the IP

#### step two: add 




reference:
- https://www.mathworks.com/help/ros/ug/connect-to-a-ros-network.html#responsive_offcanvas
- https://www.mathworks.com/matlabcentral/answers/196911-use-matlab-robotics-system-toolbox-to-receive-ros-message