# GPIO's Pinout  
Here the pin setup is given. This is done to give an overview of all pins that are used to determine which pins are still available.

|GPIO | Pin # | Purpose | Direction on raspberry|
|---|---|---|---|
| NA | 1 | 3.3v | VCC |
| NA | 2 | 5v | VCC |
| NA | 39 | GND | GND |
| 02 |  03 | Empty | None |
| 19 | 35 | PWM_Motor | out |
| 26 | 37 | PWM_Axis | out |
| 20 | 38 | PWM_Motor_Interceptor | in |
| 21 | 40 | IR_0 | in |
| 17 | 29 | Hunt_0 | in | 
| 4 | 31 | Hunt_1 | in | 
| 24 | 18 | Sonar_0 Trigger | out |
| 25 | 22 | Sonar_0 Echo | in |
| 22 | 15 | Sonar_1 Trigger | out |
| 23 | 16 | Sonar_1 Echo | in |
| 18 | 12 | Sonar_2 Trigger | out |
| 27 | 13 | Sonar_2 Echo | in |
| 5 | 11 | Hall_Sensor_0 | in |
| 6 | 7 | Hall_Sensor_1 | in |
| 10 | 19 | MOSI | out |
| 9 | 21 | MISO | in |
| 11 | 23 | SCK | out |
| 13 | 33 | CS | out |  

# Wire color coding  
For the **Type** the output is the output as seen from the raspberry. So what the raspberry sends as data to the module.

| Type | Colors |
|---|---|
| Vcc | Red, Orange |
| Gnd | Black, Grey, Brown |
| output | White, Yellow |
| input | Purple, Green, Blue |

***
Project: MS-system | Authors: Daniël, Max, Karolijn, Daan | Version: 1.0 | Date: 06/10/2017 
***