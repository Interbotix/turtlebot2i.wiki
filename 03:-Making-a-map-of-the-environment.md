# Making a map

## 01. Follow previous guides from this wiki:

The previous wiki documents will help in understanding the concepts used during map creation.

[Getting-Started](https://github.com/Interbotix/turtlebot2i/wiki/01:-Getting-Started)

[Teleoperation-and-Navigation](https://github.com/Interbotix/turtlebot2i/wiki/02:-Teleoperation-and-Navigation)

## 02. Bringup your robot:

`roslaunch turtlebot2i_bringup turtlebot2i_demo1.launch`

## 03. Teleoperate or Navigate the environment:

`roslaunch turtlebot_teleop keyboard_teleop.launch`

## 04. Saving map:

The default location for the map database created by RTAB-Map is `~/.ros/rtabmap.db` and the file will persist after stopping the turtlebot2i_bringup. You can simply copy or rename this file to make a backup, use later or share with another robot.

## 05. Viewing the map:

RTAB-Map comes with a database viewer application for more information please see:

https://github.com/introlab/rtabmap/wiki/Tools#database-viewer

## 06. Going further:

Other methods for map creation exist. One of which is called frontier_exploration:

* http://wiki.ros.org/frontier_exploration

There are also alternate packages with varying features and algorithms for creating maps:

* http://wiki.ros.org/gmapping
* http://wiki.ros.org/cartographer

You can also explore more of the features offered by RTAB-Map such as multi session mapping:

* https://github.com/introlab/rtabmap/wiki/Multi-session

## References:
* http://wiki.ros.org/turtlebot_teleop
* http://wiki.ros.org/map_server
* http://wiki.ros.org/rtabmap_ros/Tutorials/MappingAndNavigationOnTurtlebot#Autonomous_Navigation
* http://wiki.ros.org/turtlebot_navigation/Tutorials/Build%20a%20map%20with%20SLAM#On_the_TurtleBot-1