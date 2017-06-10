# Preparing linux host for ssh
1. Go to network connection >> edit connections
2. Select the wired connection the raspberry pi is connected to and click "edit"
3. In the ipv4 tab select the "shared to other computers" in the method drop down menu
4. save and exit

# Acquire ip address
1. Open the terminal
2. type in the command "hostname -I" which will return multiple ip addresses. One of these (untested: 10.42.0.1) is the ip address of the ethernet connection
3. use nmap to find the raspberry pi: "nmap -sn 10.42.0.0/24". This should return another ip address besides the host ip. This is the IP address of the raspberry pi
4. Take note of the raspberry pi's ip addresss

# Connecting to the raspberry
1. Open terminal
2. Execute command "ssh pi@xxx.xxx.xxx.xxx", where xxx.xxx.xxx.xxx is the ip address previously obtained.
3. when prompted for a password, enter the password
4. Done

***
Project: MS-system | Author: Daniël | Version: 1.0 | Date: 06/10/2017 
***