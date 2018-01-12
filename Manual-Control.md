Some notes on getting the robot started, will likely change over time.

*  source ~/catkin_ws/devel/setup.bash
*  rosparam set serial_port /dev/ttyUSB0 (If connecting the motor)
*  rosrun joy joy_node (If using joystick)

Part below is now done in a launch file
*  rosrun ax2550 ax2550_node (If connecting the motor)
*  roslaunch taurusbot taurusbot.launch
*  rosrun teleop_twist_keyboard teleop_twist_keyboard.py (If controlled by keyboard)

