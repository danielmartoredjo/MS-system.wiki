# Instal git on the raspberry
`sudo apt-get install git`

# clone the MS-system repository
Prepare a working directory  
`cd /home/pi`  
`mkdir git`  
`cd git`  

Clone the MS-system repository:  
`git clone https://AutoTrein1617@github.com/danielmartoredjo/MS-system`  
enter the password: `raspberry1617`  

Save credentials of the git account "AutoTrein1617"
1. `cd /home/pi/git/MS-system`  
2. `git config credential.helper store`  
3. `git pull` 
4. Enter password.  
5. restart the raspberry and test if worked
