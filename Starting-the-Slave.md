# Copy the latest source code of the ROS Nodes from github (Optional)  
`cd ~/git/MS-system`  
`git checkout master`  
`git pull`  
`cp -R ~/git/MS-system/ROS/* ~/catking_ws/src/`  

# Install the PWM device driver
`cd ~/git/MS-system/char_drivers/PWM_char_driver/`  
`make`  
`sudo ./driver_install.sh`  
`sudo ./driver_install.sh`  

# Manual sync the motor (Optional)
`echo "S" > /dev/pwm_drv`  

# Configure GPIO's
`cd ~/catkin_ws/src/`  
`sudo ./gpioexport.sh`  

# Build the ROS Nodes
`cd ~/catkin_ws`  
`catkin_make`  
if any errors occur or the raspberry stops responding build the nodes seperatly instead:
* Ultrasonic node: `catkin_make --pkg hc_sr04`  
* Hallsensor node: `catkin_make --pkg ky_024`  
* Bluetooth node: `catkin_make --pkg bluetooth_com` 
* motor node: `catkin_make --pkg motor_drive` 
* controlmotor node: `catkin_make --pkg controlmotor` 

# Run the ROS Nodes
`cd ~/catkin_ws/src/`  
`./ROS_start.sh`  
Note that this script runs the nodes in separate screens.  
`screen --help` shows how to use the screen command.
