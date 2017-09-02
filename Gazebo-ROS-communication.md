
### Spawning Taurus into Gazebo
assumes:
* gazebo is running
* in the same directory as taurusbot.urdf
> rosrun gazebo_ros spawn_model -file taurusbot.urdf -urdf -y 1 -model taurusbot -robot_namespace taurusbot
