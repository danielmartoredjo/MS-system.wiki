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

B8:27:EB:70:15:29
B8:27:EB:AF:FF:31

### (research)
https://www.cnet.com/how-to/how-to-setup-bluetooth-on-a-raspberry-pi-3/

https://www.raspberrypi.org/forums/viewtopic.php?p=919420#p919420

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