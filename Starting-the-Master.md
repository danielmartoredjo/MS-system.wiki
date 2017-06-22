# Steps for starting the Master
1. **Connect to the Raspberry Pi found on the master car.**  
2. **Configure GPIO's:**  
a. Go to the git repository. Default: `cd /home/pi/git/MS-system`  
b. Launch the sript file for configuring the gpio's: `sudo ./ROS/gpioexport.sh`  
3. **Make and install the PWM char driver**  
a. `cd ~/git/MS-system/char_drivers/PWM_char_driver/`  
b. `make`  
c. `sudo ./driver_install.sh`  
d. again: `sudo ./driver_install.sh`  
4. **Start the PWM driver for syncing with the motor**  
a. `echo "S" /dev/pwm_drv`  
b. wait for the sync beep  
5. **Make and Start the PWM analyzer.**  
a. `cd ~/git/MS-system/char_drivers/PWM_Analyzer/`  
b. make: `gcc PWM_Analyzer.c -o PWM_Analyzer.out -lwiringPi`  
c. launch: `sudo ./PWM_Analyzer.out`  
6. **Turn on the controller**