# Install Bluez
https://learn.adafruit.com/install-bluez-on-the-raspberry-pi/installation

# tussendoor 1 regeltje
http://stackoverflow.com/questions/23436909/where-is-the-bluetooth-bluetooth-h-located-in-linux

## of deze? (deze sowieso)
https://www.raspberrypi.org/forums/viewtopic.php?f=33&t=82575

# Example code for finding bluetooth
https://people.csail.mit.edu/albert/bluez-intro/c404.html
don't forget: gcc -o name name.c -lbluetooth

# Discoverable
(cd bluezXX/test)
https://raspberrypi.stackexchange.com/questions/7236/what-commands-do-i-use-to-make-bluetooth-discoverable-on-rpi-running-raspbian

# nice functions

hcitool

sudo hcitool lescan

Op de auto B8:27:EB:70:15:29  
los B8:27:EB:AF:FF:31  
Telefoon Karolijn C0:EE:FB:42:F4:59  
Daniel B8:27:EB:5D:7B:C9  

### (research)
https://www.cnet.com/how-to/how-to-setup-bluetooth-on-a-raspberry-pi-3/

digikey
bluetoothctl
(power on)
scan on
agent on
pair (addr)
trust (addr)
connect (addr)

echo "TEST" > /dev/rfcomm0
cat /dev/rfcomm0

https://www.raspberrypi.org/forums/viewtopic.php?t=14150&p=153257

# rfcomm
https://www.raspberrypi.org/forums/viewtopic.php?p=919420#p919420

https://www.raspberrypi.org/forums/viewtopic.php?t=135582&p=901984

http://www.uugear.com/portfolio/bluetooth-communication-between-raspberry-pi-and-arduino/

http://www.raspberry-projects.com/pi/pi-operating-systems/raspbian/bluetooth/serial-over-bluetooth

https://www.raspberrypi.org/forums/viewtopic.php?f=28&t=125922

https://askubuntu.com/questions/448412/cannot-connect-hc-05-bluetooth-module-in-ubuntu-13-04

https://myraspberryandme.wordpress.com/2013/11/20/bluetooth-serial-communication-with-hc-05/




http://people.csail.mit.edu/albert/bluez-intro/index.html

gcc -o name name.c -lbluetooth