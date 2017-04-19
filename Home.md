# Welcome to the MS-systeem wiki!
Some URL's
[ROSberry install guide](http://wiki.ros.org/ROSberryPi/),
[ROS wiki](http://wiki.ros.org/)

## Preparing windows host for ethernet connection (Ignore steps 3 to 8)
1. go to "Control Panel > Network and internet > Network and Sharing Center"
2. click "change adapter setting"
3. go t properties of ethernet
4. select "internet protocol version 4 (TCP/ipv4)"
5. click on properties
6. enter a static ip address eg: 192.168.0.235
7. enter subnet mask 255.255.255.0
8. OK
9. go to properties of Wi-Fi
10. select tab sharing
11. check the two boxes and if neccesary select "ethernet" in the dropdown menu
12. OK

## Aqcuire ip adress of the raspberry pi
Raspberry Pi Hostname: pi-desktop
Password: "raspberry"
In cmd enter command "ping pi-desktop". This will show the ip-address

## Connecting to the raspberry pi with ssh
1. Start the linux in the virtual machine.
2. Open a terminal
3. enter the command

## Connecting with the raspberry with linux based OS:
1. Open terminal
2. Execute command "ssh pi@xxx.xxx.xxx.xxx", where xxx.xxx.xxx.xxx is the ip address previously obtained.
3. when prompted for a password, enter the password
4. Done