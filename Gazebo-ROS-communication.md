
***

***
For more info: http://gazebosim.org/tutorials?tut=ros_comm

### Spawning Taurus into Gazebo
assumes:
* gazebo is running
* in the same directory as taurusbot.urdf

`rosrun gazebo_ros spawn_model -file taurusbot.urdf -urdf -y 1 -model taurusbot -robot_namespace taurusbot`

### Deleting Taurus into Gazebo
`rosservice call gazebo/delete_model '{model_name: taurusbot}'`


***

***

***
