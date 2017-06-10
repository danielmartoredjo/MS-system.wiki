
***
# Installing necessary headers (optional)
`sudo apt-get install raspberrypi-kernel-headers`

# Pinout setup
Motor PWM output: GPIO19.  
Axis PWM output: GPIO26.  

# Running the device driver
navigate to the directory, then
`make`  
`sudo insmod PWM_device_driver.ko`

# Set read and write priority
Only use this responsibly. 
login as super user: `sudo su`  
navigate to the char device driver `cd /dev/`  
change the priorities: `chmod 0664 pwm_drv`  
logout from super user: `exit`  

Skipping this step might result in not being able to read/write to the char device driver.  
If you still can't read/write properly after this step, try 0666 as priority.  
If all else fails.. consult google.  

# Commands for the device driver
file location: `/dev/`  
file name: `pwm_drv`  

## Read return: (cat /dev/pwm_drv)
`F60M1680A1450`  -- Frequentie 60 Hz, Motor active time 1680 us, Axis active 1450  

## Write (echo "Message" > /dev/pwm_drv)
Start: "S"  
Stop:  "C"  
Change Motor active time: "M2000" -- set the motor pwm active time to 2000 microseconds  
Change Axis active time: "A1400" -- set the axis pwm active time to 1400 microseconds  
### note: 
**Always send either 1 or 5 characters.**  
**Send only chars (String)**  
**Always send in upper cases**  
example: "M0080" -- set the motor pwm active time to 80 microseconds.

***
Project: MS-system | Author: Daniël | Version: 1.0 | Date: 06/10/2017 
***