# The controlmotor_node folder build up  
When located inside the nodes map which is located at:  
`cd catkin_ws/src/ros-*/`  
(*) = name of the node.  

The folders and files shown in the following image should be present.
![](https://github.com/danielmartoredjo/MS-system/blob/ros/wiki-images/controlmotor_node.PNG)  

# The package.xml    
When opening the file `package.xml` the package information is shown. This needs to be changed according to the node that is used. Out of this package only the lines that need to be changed per node are given.

```xml
<name>controlmotor</name>
  <version>0.0.1</version>
  <description>The controlmotor package</description>
```
Here it is evident that the **name** in this case should be controlmotor since it is for the controlmotor-node. The version of the package can be changed if the package is finished then it should be set to **version** 1.0.0 this is done for clarity. At last the **discription** should be `The <name> package`. 

# The CMakelist.txt 
In this part the CMakelist.txt file will be eddited accordingly. Here will also only the code be shown that needs to be changed per node.  
The first line that needs changing is `project(<name>)` here in the name of the package should be stated to keep the whole node consistent.
Next up **find_package** should look like this:
```xml
find_package(catkin REQUIRED COMPONENTS
  roscpp
  rospy
  std_msgs
  message_generation
#  sensor_msgs
)
```

Then in **add_message_files** the `.msg` file(s) should be stated. 
```xml
 add_message_files(
   FILES
   control_sensor.msg
 )
```

**generate_messages** has to look like this in order to be able to use the std_msgs. 
```xml
 generate_messages(
   DEPENDENCIES
   std_msgs  # Or other packages containing msgs
 )
```

**add_executable** give the node name and the path to the cpp file from the node folder.
```xml
add_executable(controlmotor_node src/controlmotor_node.cpp)
```

**target_link_libraries** here specify need to be specified to link a library or executable target against.
```xml
target_link_libraries(controlmotor_node
  ${catkin_LIBRARIES}
  wiringPi
)
```

# The messages  
If the folder is changed to msg the following file should be located there.  
`*_sensor.msg`  
(*) = name to make it clear to which node it belongs.

Inside this file the data that is published to the node is put. Here only the type of the published variable is given and the name. If this variable with the stated type exists on the node it will be shown on the msg. Due to this node not having any publishes on it. The example will show the `.msg` file of the motor_drive_node.  
```
Header header           # timestamp in the header is the time the ranger
                        # returned the distance reading

string sensor_id        # gives sensor id 

float32 pwA     # value the Axis pulse width is set too

float32 pwM    # value the Motor pulse width is set too
```
In the code writing to this values is done by:

```objective-c
motor_drive::drive_sensor drive;
drive.sensor_id = "motor_drive";

while(ros::ok()) {
    for (int i = 0; i < motor_drives.size(); ++i) {
      drive.header.stamp = ros::Time::now(); 
      motor_drives[i].pwA = pwA;
      motor_drives[i].pwM = pwM;
      drive.pwA = motor_drives[i].motor_axis();
      drive.pwM = motor_drives[i].motor_speed();
      drive_pubs[i].publish(drive);
    }
}
```
Every thing in the code that is written as `drive.*` is a variable that is stated in the `.msg` file. If during the running of the nodes you want to see the values that get published to the msg you need to excute the following command in the terminal.  
`rostopic echo /*`  
(*) = the name of the node. 


# Source code example  
In part the code of the control_motor_node will be shown. This is to give an example of how the code could look like. Every line has comments to ensure it is easy to replicate when creating new nodes or new subscribers/publishers. 
 
When navigating from the node folder the code will be located in `src/*.cpp`. 

```objective-c
#include <vector>
#include <std_msgs/Float32.h> //nodig om naar de std_msgs/Float32 te kunnen publishen.
#include <stdio.h>
#include <unistd.h>
#include <stdlib.h>
#include <ros/ros.h>
#include <controlmotor/control_sensor.h> //nodig om de custom msg te gebruiken
#include <wiringPi.h>

using namespace std;

float hc_range;

namespace controlmotor_node {
//Github commments

 class Control {
  public:
   Control(int d) : signal_(d) {
     pinMode(signal_, INPUT);
     }
 private:
  int signal_;
 }; 
}


float npwM = 1520; //variable voor de motorcontrol
float npwA = 1380; //variable voor de axiscontrol
float pwm(void) //pwm functie
{
  if(hc_range >= 25.0) //kijkt wanneer de opgehaalde range >= 25
  {
   npwA = 1650; //zet the axis actieve periodetijd op 1650 us
   npwM = 1600; //zet the motor actieve periodetijd op 1600 us
  }
  else if(hc_range < 25.0) //kijkt wanneer de opgehaalde range < 25
  {
   npwA = 1100; //zet the axis actieve periodetijd op 1100 us
   npwM = 1400; //zet the motor actieve periodetijd op 1400 us
  } 
 return 0;
}

// dit is de subcriber functie, deze haalt de data op die in de hc_sr04Cb op std_msgs/Float32 komt.
void hc_sr04Cb(const std_msgs::Float32::ConstPtr& msg){
hc_range  = msg->data; //hier wordt de data van de msg in de variable hc_range gezet
}



int main(int argc, char **argv) {
  ROS_INFO("Starting node"); // bericht dat de node start
  ros::init(argc, argv, "controlmotor"); //geef de naam van de node
  ros::NodeHandle node; //is nodig voor interne node handling van ros
  ros::Rate rate(10);  // geeft the update snelheid van de node naar de subscribers/publishers in Hz
  

  //stelt in welke pinnen het programma gebruikt alleen dit werkt niet helemaal via deze manier.
  //wss kan dit weg gelaten worden omdat de pinnnen nu via een script worden gezet 
  wiringPiSetupSys();
  vector<controlmotor_node::Control> controlmotors;
  controlmotors.push_back(controlmotor_node::Control(18));

  //maakt een schrijven/publisher aan, hier schrijft hij naar de node motor_speed en hij stuurt een Float32.
  ros::Publisher speed_pubs = node.advertise<std_msgs::Float32>("motor_speed", 100); 
  //maakt een schrijven/publisher aan, hier schrijft hij naar de node motor_axis en hij stuurt een Float32.
  ros::Publisher axis_pubs = node.advertise<std_msgs::Float32>("motor_axis", 100);

  /*maakt een luisteraar/subscriber aam, hier luisterd hij naar de node hc_sr04_range. Wanneer er iets op gepublished wordt
  gaat dat naar de eerder genoemde subscriber functie. Hier moet dan het juiste formaat informatie uitgehaald worden.*/
  ros::Subscriber sub = node.subscribe("hc_sr04_range", 1000, hc_sr04Cb);

  
  std_msgs::Float32 npwA_send; //mischien ook overbodig, maar hier wordt een variable gemaakt van hetzelfde type als de msg
  std_msgs::Float32 npwM_send;
  while(ros::ok()) {
    pwm();
    npwA_send.data = npwA; //hier wordt de in de if state genoemde variable in de variable gezet die hierboven gegeven is.
    npwM_send.data = npwM;
    axis_pubs.publish(npwA_send); //nu wordt de variable gepublished naar axis_pubs, dat is de motor_axis node die een float32 published
    speed_pubs.publish(npwM_send);
    ros::spinOnce(); //standaard ros functie
    rate.sleep(); //laat de node slapen aan de hand van de ingesteld frequentie.    
  }
  return 0;
}
```

***
Project: MS-system | Author: Daan | Version: 1.0 | Date: 06/10/2017 
***