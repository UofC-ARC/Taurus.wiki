
For more info: http://gazebosim.org/tutorials?tut=ros_comm

### Spawning Taurus into Gazebo
assumes:
* gazebo is running
* in the same directory as taurusbot.urdf

`rosrun gazebo_ros spawn_model -file taurusbot.urdf -urdf -y 1 -model taurusbot -robot_namespace taurusbot`

### Deleting Taurus in Gazebo
`rosservice call gazebo/delete_model '{model_name: taurusbot}'`


### Using Rosbag
Get list of current topics (can only record published topics)

`rostopic list -v`

Create a bag file in the current directory to record the cmd_vel topic:

`rosbag record cmd_vel`

Replay the recorded bag file

`rosbag play <bag file name>`

