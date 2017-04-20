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
