You can run your Matlab code in your own operating systems(MAC or Win)(call YOUR_PC)   
while running the ROS system in the virtual machine(call VM_PC). There are the guidance: 

- refer to : https://www.mathworks.com/matlabcentral/answers/196911-use-matlab-robotics-system-toolbox-to-receive-ros-message

#### 1. keep these two systems in the shared network, get both hostname and IP.

For example, in Ubuntu, simply run:
```
$ hostname
```
to get name, while run:
```
ifconfig -a 
```
to get the IP

#### 2. In YOUR_PC host file, add the hostnames and IP address of both computer(one with matlab, one with ROS)

- To find your host file:
Ubuntu (/etc/hosts), Windows host file (/windows/system32/driver/etc/host), Mac(/private/etc/hosts)

#### 3. In VM_PC host file, do the same as previous steps
in /etc/hosts
add as (fill it as the IP and hostname you get):
```
xxx.xxx.xx.xx  	VM_PC_HOSTNAME
###.###.##.##	YOUR_PC_HOSTNAME
```

#### 4. Turn off all the firewalls on both computers (if there is any)

#### 5. Reboot both machines to make the new host files effective 

#### 6. Set the following environment variables on VM_PC

In the terminal, run:
```
$ sudo gedit ~/.bashrc
```
Add this in .bashrc file, save and then restart terminal
```
  export ROS_MASTER_URI=http://VM_IP:11311
  export ROS_IP=VM_IP
```

In matlab, run these in the command line:     
```
  setenv('ROS_MASTER_URI','http://VM_IP:11311')
  setenv('ROS_IP','YOUR_PC_IP')
```

(remember to change VM_IP, YOUR_PC_IP to the IPs you get)   

Then you can run the Matlab code to initial your ros

Other reference:
- https://www.mathworks.com/matlabcentral/answers/196911-use-matlab-robotics-system-toolbox-to-receive-ros-message