# Gebruik en idee  
message from client (master) to server (slave):
"VXXXX_AYYYY"  
XXXX -> snelheid in rpm  
YYYY -> versnelling in (whatever de sensor geeft of m/s2 of something)  
"STOP" in geval van noodsituaties, door dit signaal moet de slave stoppen met rijden
  
## Install BlueZ
http://www.kernel.org/pub/linux/bluetooth/bluez-5.45.tar.xz //(find latest version and change version number accordingly)  

cd ~  
wget http://www.kernel.org/pub/linux/bluetooth/bluez-5.45.tar.xz  
tar xvf bluez-5.45.tar.xz  

cd bluez-5.45  

sudo apt-get update  
sudo apt-get install -y libusb-dev libdbus-1-dev libglib2.0-dev libudev-dev libical-dev libreadline-dev  

./configure  

make  

sudo make install  

sudo apt-get install libbluetooth-dev  
  
//checks  
systemctl status bluetooth // gives the status of bluetooth, it should be active  
systemctl enable bluetooth // enables bluetooth to start when the raspberry starts  
systemctl start bluetooth // starts bluetooth  

### source  
https://learn.adafruit.com/install-bluez-on-the-raspberry-pi/installation  
https://www.raspberrypi.org/forums/viewtopic.php?f=33&t=82575  


## Code etc with BlueZ  
http://people.csail.mit.edu/albert/bluez-intro/index.html  
4.2 gives code for client and server  
build with -> gcc -o name name.c -lbluetooth  

## Just connect with something for testing purposes or whatever  
bluetoothctl  
(power on) if needed  
scan on  
agent on  
pair (addr)  
trust (addr)  
connect (addr)  

### Source 
https://www.digikey.com/en/maker/blogs/raspberry-pi-3-how-to-configure-wi-fi-and-bluetooth/03fcd2a252914350938d8c5471cf3b63

## Raspberry bluetooth adressen  
Op de auto B8:27:EB:70:15:29  
los B8:27:EB:AF:FF:31  
Telefoon Karolijn C0:EE:FB:42:F4:59  
Daniel B8:27:EB:5D:7B:C9  


  
  
  

# OLD
# Discoverable
(cd bluezXX/test)
https://raspberrypi.stackexchange.com/questions/7236/what-commands-do-i-use-to-make-bluetooth-discoverable-on-rpi-running-raspbian

# nice functions

hcitool

sudo hcitool lescan

### (research)
https://www.cnet.com/how-to/how-to-setup-bluetooth-on-a-raspberry-pi-3/

https://www.raspberrypi.org/forums/viewtopic.php?t=14150&p=153257

# rfcomm
https://www.raspberrypi.org/forums/viewtopic.php?p=919420#p919420

https://www.raspberrypi.org/forums/viewtopic.php?t=135582&p=901984

http://www.uugear.com/portfolio/bluetooth-communication-between-raspberry-pi-and-arduino/

http://www.raspberry-projects.com/pi/pi-operating-systems/raspbian/bluetooth/serial-over-bluetooth

https://www.raspberrypi.org/forums/viewtopic.php?f=28&t=125922

https://askubuntu.com/questions/448412/cannot-connect-hc-05-bluetooth-module-in-ubuntu-13-04

https://myraspberryandme.wordpress.com/2013/11/20/bluetooth-serial-communication-with-hc-05/

***
Project: MS-system | Author: Karolijn | Version: 1.0 | Date: 06/10/2017 
***
