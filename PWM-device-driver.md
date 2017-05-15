# Pinout setup
Motor PWM output: GPIO18.  
Axis PWM output: GPIO17.  

# Running the device driver
navigate to the directory, then
`make`  
`sudo insmod PWM_device_driver.ko`

# Commands for the device driver
file location: `/dev/`  
file name: `pwm_drv`  

## Read return:
`F60M1680A1450`  -- Frequentie 60 Hz, Motor active time 1680 us, Axis active 1450  

## Write
Start: "S"  
Stop:  "C"  
Change Motor active time: "M2000" -- set the motor pwm active time to 2000 microseconds  
Change Axis active time: "A1400" -- set the axis pwm active time to 1400 microseconds  
### note: 
**Always send either 1 or 5 characters.**  
**Send only chars (String)**  
**Always send in upper cases**  
example: "M0080" -- set the motor pwm active time to 80 microseconds.