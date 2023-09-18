
### Referance

https://wiki.ros.org/rosserial_arduino/Tutorials/Arduino%20IDE%20Setup

using UART Arduino will be a full fledged ROS node which can directly publish and subscribe to ROS messages, publish TF transforms, and get the ROS system time.



### make use ROS directly with the Arduino IDE (Installing from Binary code given below)

sudo apt-get install ros-noetic-rosserial-arduino

### rosserial provides a ROS communication protocol that works over your Arduino's UART

sudo apt-get install ros-noetic-rosserial

###now we have installed the necessary packages

####Install arduino IDE and add ros_lib library. 

>click to the "Sketch" menu, and then Include Library > Manage Libraries. search for Rosserial arduino library and install it.(If showing any error also search for rosserial arduino library in google and download the latest zip file for the library and add it to the IDE by going to Manage Libraries and add a Zip file.


##Install ros_lib into the Arduino Environment( from the official page)
[The preceding installation steps created the necessary libraries, now the following will create the ros_lib folder that the Arduino build environment needs to enable Arduino programs to interact with ROS.

In the steps below, <sketchbook> is the directory where the Linux Arduino environment saves your sketches. Typically this is a directory called sketchbook or Arduino in your home directory. e.g cd ~/Arduino/libraries

Alternately, you can install into a Windows Arduino environment.

Ros_lib installation instructions are different for groovy source (catkin) than for earlier (rosbuild) or binary releases. Be sure you've selected the correct build system above to see appropriate instructions - catkin for a groovy source build, rosbuild otherwise.


Note: you have to delete libraries/ros_lib, if present, in order to regenerate as its existence causes an error. "rosrun rosserial_arduino make_libraries.py" creates the ros_lib directory.


  cd <sketchbook>/libraries
  rm -rf ros_lib
  rosrun rosserial_arduino make_libraries.py

]


### ~/snap/arduino/85/Arduino/libraries is the location of the arduino libraries folder in my case. Insall the required library for arduino

$ rosrun rosserial_arduino make_libraries.py  ~/snap/arduino/85/Arduino/libraries



#Add the user too the dialout group

$ sudo usermod -a -G dialout user




$ roscore

### in another terminal to know the port number

$ dmesg |grep "ch341-uart converter now"|tail -1 | grep -o  ttyUSB[0-9]

$ rosrun rosserial_arduino serial_node.py /dev/ttyUSB0

In another terminal
$ rostopic list
$ rostopic pub servo_1 std_msgs/UInt16 45
$ rostopic pub servo_2 std_msgs/UInt16 45
$ rostopic pub servo_3 std_msgs/UInt16 45

Ctrl+C to close individual terminals
Solutions for possible issues: 
1. To give permission to a USB port
$ ls /dev/ |grep USB
Port name will be displayes
$ sudo chmod a+rw /dev/ttyUSB0 (Give the port name)
Try again




# CODE FOR ARDUINO




/*
 * rosserial Servo Control Example
 *
 * This sketch demonstrates the control of hobby R/C servos
 * using ROS and the arduiono
 * 
 * For the full tutorial write up, visit
 * www.ros.org/wiki/rosserial_arduino_demos
 *
 * For more information on the Arduino Servo Library
 * Checkout :
 * http://www.arduino.cc/en/Reference/Servo
 */
 
#if defined(ARDUINO) && ARDUINO >= 100
  #include "Arduino.h"
#else
  #include <WProgram.h>
#endif
 
#include <Servo.h> 
#include <ros.h>
#include <std_msgs/UInt16.h>
 
ros::NodeHandle  nh;
 
Servo servo_1;
Servo servo_2;
Servo servo_3;
 
void servo_cb_1( const std_msgs::UInt16& cmd_msg){
  servo_1.write(cmd_msg.data); //set servo angle, should be from 0-180  
  digitalWrite(13, HIGH-digitalRead(13));  //toggle led  
}
 
void servo_cb_2( const std_msgs::UInt16& cmd_msg){
  servo_2.write(cmd_msg.data); //set servo angle, should be from 0-180  
  digitalWrite(14, HIGH-digitalRead(14));  //toggle led  
}
 
void servo_cb_3( const std_msgs::UInt16& cmd_msg){
  servo_3.write(cmd_msg.data); //set servo angle, should be from 0-180  
  digitalWrite(15, HIGH-digitalRead(14));  //toggle led  
}
ros::Subscriber<std_msgs::UInt16> sub_1("servo_1", servo_cb_1);
ros::Subscriber<std_msgs::UInt16> sub_2("servo_2", servo_cb_2);
ros::Subscriber<std_msgs::UInt16> sub_3("servo_3", servo_cb_3);
 
void setup(){
  pinMode(13, OUTPUT);
  pinMode(14, OUTPUT);
  pinMode(15, OUTPUT);
 
 
  nh.initNode();
  nh.subscribe(sub_1);
  nh.subscribe(sub_2);
  nh.subscribe(sub_3);
 
  servo_1.attach(9); //attach it to pin 9
  servo_2.attach(10); //attach it to pin 9
  servo_3.attach(11); //attach it to pin 9
}
 
void loop(){
  nh.spinOnce();
  delay(1);
}