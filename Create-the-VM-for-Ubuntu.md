This is the guide to set up VM from starches



### 1. Download the Linux ISO

[Ubuntu 18.04.4 LTS download](https://releases.ubuntu.com/18.04/)

named: ubuntu-18.04.4-desktop-amd64.iso  (2.0G)



Now you have installed VirtualBox and ISO for Linux. Next is to install Linux in VirtualBox.



### 2: Set up the virtual machine


- Start VirtualBox, click on the "New", then into the "create the virtual machine" window:


<p align="center">
   <img src="img/vm1.png" width="80%" height="80%">
</p>





- Give a name for the VM(eg: "MEAM520Fall"), choose type as "linux", version as "ubuntu(64-bit)", then click next


<p align="center">
   <img src="img/vm2.png" width="80%" height="80%">
</p>


- Allocate RAM to the virtual OS. depend on your system's storage, I set up 2GB.

<p align="center">
   <img src="img/vm3.png" width="80%" height="80%">
</p>

- Hard disk. keep default as "Create a virtual hard disk now"

<p align="center">
   <img src="img/vm4.png" width="80%" height="80%">
</p>

- Hard disk file type. keep default as VDI file type.

<p align="center">
   <img src="img/vm5.png" width="80%" height="80%">
</p>

- Storage on the physical hard disk. Choose “Dynamically allocated” 

<p align="center">
   <img src="img/vm6.png" width="80%" height="80%">
</p>

- File location and size. The recommended size is 10 GB. You can give more space if possible, then click "create".

<p align="center">
   <img src="img/vm7.png" width="80%" height="80%">
</p>

- now the VM appears on the left side of the window, right-click it, choose the settings. Then click "system" , enable "Network" in the Boot Order; 

<p align="center">
   <img src="img/vm8.png" width="80%" height="80%">
</p>

- Click "Network ", choose Attached to "Bridged Adapter"

<p align="center">
   <img src="img/vm9.png" width="80%" height="80%">
</p>

### 3. Start the VM

- Click the start button, select the start-up disk, browse and choose "Ubuntu-18.04.4-desktop-amd64.iso" you have download.

<p align="center">
   <img src="img/vm10.png" width="80%" height="80%">
</p>

- you’ll find yourself inside Linux, and have the guide to install it.

<p align="center">
   <img src="img/vm11.png" width="80%" height="80%">
</p>


*don't worry to select ‘Erase disk and install Ubuntu’.


<p align="center">
   <img src="img/vm12.jpg" width="30%" height="30%">
</p>

### 4. Adjust the screen

When you open the virtual systems, you will find that the default resolution is 640 * 480(too small). 



<p align="center">
   <img src="img/setscreen0.png" width="80%" height="80%">
</p>


If you would like to adjust the revolution, follow the guide here: [Adjust the Resolution](https://github.com/yuwei-wu/meam520_sim/wiki/Adjust-the-screen-resolution) 