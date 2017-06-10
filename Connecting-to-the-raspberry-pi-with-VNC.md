This method works for linux operating systems. A Windows host can still use this method with the use of a virtual machine running a linux OS.

# Preparing the Host (linux)
Open terminal and install remmina by executing the following command:  
>sudo apt-get update  
>sudo apt-get install remmina  

# Preparing the raspberry pi
Open terminal and install tightvncserver by executingg the following command:  
>sudo apt-get update  
>sudo apt-get install tightvncserver  

create a new server in the terminal as follows:  
>vncserver :1 -geometry 1920x1080 -depth 24  
>tightvncpasswd    

now enter a password (You can just use "raspberry")

# Establishing connection
On the PC open remmina and make a new connection with the corresponding settings. It should look like this:  
![](https://github.com/danielmartoredjo/MS-system/blob/master/wiki-images/VNC.PNG)

Now connect and viola.

***
Project: MS-system | Author: Daniël | Version: 1.0 | Date: 06/10/2017 
***
