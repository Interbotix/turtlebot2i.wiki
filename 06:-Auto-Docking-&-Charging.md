# Self charging with Kobuki Docking Station

## 01. Follow previous guides from this wiki:

The previous wiki documents will help before auto docking:

[Getting-Started](https://github.com/Interbotix/turtlebot2i/wiki/01:-Getting-Started)

## 02. Bringup your robot:

`roslaunch turtlebot2i_bringup turtlebot2i_demo1.launch`

## 03. Initiate auto docking sequence:

The robot can automatically dock with the docking station in an appropriate area and the robot within a 2 meter wide by 5 meter long area in front of the station. 

`roslaunch kobuki_auto_docking activate.launch`

## References:
* http://wiki.ros.org/kobuki/Tutorials/Automatic%20Docking