###Referance
https://www.youtube.com/watch?v=G-XXnPHYhxs&ab_channel=RoboticsandROSLearning

Works in Noetic.[Generate header files ]
First you need to clone the git package to src. then catkin_make and then catkin_make install . Then rosrun rosserial_arduino make_libraries.py ~/sketchbook/libraries [package name]. Then you can see the ros_lib folder is generated. move it to the library folder of arduino. You wont get this error. If any error like 'nullptr' not declared. uninstall current version of arduino ide and install arduino 1.8.18 version.