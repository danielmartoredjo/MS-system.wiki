# Preparing windows host for ethernet connection   
**(Ignore steps 3 to 8)**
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

# Acquire ip address of the raspberry pi
Raspberry Pi Hostname: mspi  
Password: "raspberry"  
In cmd enter command "ping mspi". This will show the ip-address

# Connecting to the raspberry pi with ssh
## 1. Using a virtual machine with Linux.
1. Start the virtual machine and open a terminal. 
2. Execute command "ssh pi@xxx.xxx.xxx.xxx", where xxx.xxx.xxx.xxx is the ip address previously obtained.
3. when prompted for a password, enter the password.
4. Done.

## 2. Using PuTTY
PuTTY is a executable for windows which can be downloaded from their official website: [PuTTY](http://www.putty.org/)
1. Start PuTTY.
2. Select "Session" in the category side-bar.
3. Select "SSH" in the "Connection type" box.
4. Enter the Host Name (or IP address): "mspi" or "pi@mspi" or "xxx.xxx.xxx.xxx" or "pi@xxx.xxx.xxx.xxx", where xxx.xxx.xxx.xxx is the ip address previously obtained.
5. Set the Port to 22.
6. Open the connection.
7. Enter the user name "pi" if prompted (Only of you didn't use the pi@ in putty)
8. Enter the password and done.

***
Project: MS-system | Author: Daniël | Version: 1.0 | Date: 06/10/2017 
***