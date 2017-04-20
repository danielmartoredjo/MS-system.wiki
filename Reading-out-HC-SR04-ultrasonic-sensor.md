# Getting github repository 

Open terminal and navigate to src folder in your catkin workspace:

> cd ~/catkin_ws/src

Then clone the repository using:

git clone -b <branch> <address>

For example, if you are looking to run it in ros hydro, your command could look like:

 git clone -b hydro-devel https://github.com/ros/common_msgs.git

Once it is completed, do the following:

cd ~/catkin_ws 
catkin_make