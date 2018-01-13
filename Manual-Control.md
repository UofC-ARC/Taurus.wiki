
Before you start:
1. **Make sure that the robot wheels are OFF the ground.**
2. Connect the motor cable (brown ribbon) to the laptop.
3. Connect the controller's usb receiver into the laptop.

Connect the motor 
*  rosrun ax2550 ax2550_node
*  rosparam set serial_port /dev/ttyUSB0

Source catkin workspace
*  source ~/catkin_ws/devel/setup.bash


Adjust permissions
*  rosparam set joy_node/dev "/dev/input/js0" (If connecting the motor)
*  sudo chmod a+rw /dev/input/js0     _(joysticK)_
*  rosrun joy joy_node                _(joystick)_
*  rosrun teleop_twist_joy teleop_node _(joystick)_
*  rosrun teleop_twist_keyboard teleop_twist_keyboard.py _(keyboard)_

JoyStick Control

Hold Down 1 and use Left Joystick for movement. May need to press Mode first.

Example of how to pass in parameters for teleop_twist_joy:

`rosrun teleop_twist_joy teleop_node _axis_linear:=2.0`

Further Details on teleop_twist_joy:

http://wiki.ros.org/teleop_twist_joy

Further Details for the JoyStick Node:

http://wiki.ros.org/joy/Tutorials/ConfiguringALinuxJoystick




IGNORE PART BELOW:

Part below is now done in a launch file
*  rosrun ax2550 ax2550_node (If connecting the motor)
*  roslaunch taurusbot taurusbot.launch
*  rosrun teleop_twist_keyboard teleop_twist_keyboard.py (If controlled by keyboard)

