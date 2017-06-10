# Getting github repository 

Open terminal and navigate to src folder in your catkin workspace:

> cd ~/catkin_ws/src

After this find the clone or download button on the github copy the link to clipboard and then clone the repository using:

> git clone https://github.com/matpalm/ros-hc-sr04-node.git

Once it is completed, do the following:

> cd ~/catkin_ws 
> catkin_make 

# Setting up the GPIO

First of a script needs to be made using nano. Here the GPIO ports will be configured.

![](https://github.com/danielmartoredjo/MS-system/blob/wiki-gpioscript/wiki-images/afbeelding.png)

In the picture above we can see how the GPIO gets configured.

When the script is finished it can be run by entering.

> sudo ./gpioexport.sh

The HC-SR04 module can now be connected to the GPIO according to the configuration. Trigger should be connected to the a GPIO pin set on output. Echo should have an 1k resistor in serie and has to be connected to a pin set to input. The Vcc is connected to the 5v and the ground to the ground  

Now everything is configured and the roscore can be start. Then a new terminal should be opened where the rosnode is going to be running. (more on this can be found at [ROS tutorials](wiki.ros.org/ROS/Tutorials).) 

> rosrun hc_sr04 hc_sr04_node

This terminal will show if the sensors are connected correctly by showing an error message.

Next up the following code can be used to find all the currently running topics. If these topics are echoed the terminal will show the data that is generated and published on the topic.

> rostopic list
> rostopic echo /{topic name} 

***
Project: MS-system | Author: Daan | Version: 1.0 | Date: 06/10/2017 
***
