# Preparing windows host for ethernet connection (Ignore steps 3 to 8)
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

## Acquire ip address of the raspberry pi
Raspberry Pi Hostname: pi-desktop  
Password: "raspberry"  
In cmd enter command "ping pi-desktop". This will show the ip-address

# Preparing linux host for ssh
1. Go to network connection >> edit connections
2. Select the wired connection the raspberry pi is connected to and click "edit"
3. In the ipv4 tab select the "shared to other computers" in the method drop down menu
4. save and exit

## Acquire ip address
1. Open the terminal
2. type in the command "hostname -I" which will return multiple ip addresses. One of the (untested: 10.42.0.1) is the ip address of the ethernet connection
3. use nmap to find the raspberry pi: "nmap -sh 10.42.0.0/24". This should return another ip address besides the host ip.
4. Take note of the raspberry pi's ip addresss

# Connecting to the raspberry pi with ssh
1. Start the linux in the virtual machine.
2. Open a terminal
3. enter the command

# Connecting with the raspberry with linux based OS:
1. Open terminal
2. Execute command "ssh pi@xxx.xxx.xxx.xxx", where xxx.xxx.xxx.xxx is the ip address previously obtained.
3. when prompted for a password, enter the password
4. Done