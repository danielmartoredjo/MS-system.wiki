RPM => rotations per minute,
one rotation is "pi"*"diameter wheel"
pi = omtrek/diameter

diameter 63 mm   <=   https://www.conrad.nl/nl/reely-deathwatcher-evo-brushed-110-rc-auto-elektro-straatmodel-4wd-rtr-24-ghz-1289806.html


one rotation = 63 mm * pi = 197.92 mm = 19,79 cm




/*
First, we have to make sure that our elapse value is not Zero to avoid DivisionByZero error.

Round Per Minute (rpm) can be calculated using : rpm = 1/elapse * 60
where 1 is referring to 1 complete rotation and 60 is referring to 60 seconds.

circ_cm (wheel circumference) can be calculated using : 2 x pi x radius

dist_km (distance moved in km) can be calculated using : dist_km = circ_cm/100000

km_per_sec (speed in KM/s) calculated using: km_per_sec = dist_km / elapse

km_per_hour (speed in KM/h) calculated using: km_per_hour = km_per_sec * 3600

***
Project: MS-system | Author: Max | Version: 1.0 | Date: 06/10/2017 
***