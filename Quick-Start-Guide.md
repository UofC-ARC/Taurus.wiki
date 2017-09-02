Some notes on getting the robot started, this will change in the future.

How to run AX2550 node (the driver that connects ROS to the robot's motors)
* rosparam set serial_port /dev/ttyUSB0
*  go to catkin_ws dir
*  source devel/setup.bash, now rosrun will see the ax2550 package
*  rosrun ax2550 ax2550_node