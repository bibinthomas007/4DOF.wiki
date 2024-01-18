# Installed arduino ide and installed ros_lib from the terminal.

by using

rosrun rosserial_arduino make_libraries.py ~/snap/arduino/85/Arduino/libraries


# Adding Custom Messages(Generating Message Header File)

rosrun rosserial_client make_library.py path_to_libraries your_message_package
#in our case
rosrun rosserial_client make_library.py ~/snap/arduino/85/Arduino/libraries 3-DOF_Manipulator-master
# This will copy

Floats_array.h is not a default ros message. This is generated in the "three_dof_planar_manipulator" package. So this is a custom message. To add custom message headers to arduino library, delete the old "ros_lib" folder(if exists) inside ~/sketchbook/libraries and run below command,

Command: rosrun rosserial_arduino make_[libraries.py](https://www.youtube.com/redirect?event=comments&redir_token=QUFFLUhqbXFxMjNFbTBNZ3U4elA3cTFsV2N0dUtXcGJpd3xBQ3Jtc0tsN0sya0dac0pCbkxXMGdOam9pY1M5d1p2WU14Qk1Tb1NEX2tmSzVaRzJzYkh6STliQTFhcjBqN2xhWjdTZ21pNUxtVXYtQzlJcnE5N3RsZXRCdHJiR2JfYU1XaUJqdGRUUVhaRVgwRW1YbjNrMk5vbw&q=http%3A%2F%2Flibraries.py%2F&stzid=Ugztbu52PCGy3LIl5sR4AaABAg.8wjkfgJlCmR9-vLHtPS-mU) ~/sketchbook/libraries