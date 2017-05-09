Setup a separate PC on the network to act as a dedicated monitoring station. 

## Requirements
Ubuntu 16.04+ w/ ROS Kinetic

Follow Build Instructions in this wiki:

[Full-Build-Instructions](https://github.com/Interbotix/turtlebot2i/wiki/Full-Build-Instructions)

## Remote view the robot

`export ROS_MASTER_URI=http://my.robot.address:11311`

`roslaunch turtlebot2i_bringup remote_view.launch`