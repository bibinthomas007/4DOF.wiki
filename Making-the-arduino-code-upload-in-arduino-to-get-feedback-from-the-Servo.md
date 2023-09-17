# Installed arduino ide and installed ros_lib from the terminal.
# Adding Custom Messages(Generating Message Header File)

rosrun rosserial_client make_library.py path_to_libraries your_message_package
#in our case
rosrun rosserial_client make_library.py ~/snap/arduino/85/Arduino/libraries 3-DOF_Manipulator-master
# This will copy