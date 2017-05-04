## Setup your sources.list
`sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'`

## Set up your keys
`sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116`

`sudo apt update && sudo apt-get upgrade`

**Optional:**

`sudo apt remove libreoffice*`

## VNC/remote ssh Setup:
`sudo apt install vino ssh gedit`

`vino-preferences`

**Check:**
* Allow other users to view your desktop
* Allow other users to control your desktop

**Uncheck:**
* You must confirm each access to this machine.

### Disable require-encryption if your VNC client does not support it.

* Ubuntu: 

`gsettings set org.gnome.Vino require-encryption false`

* Ubuntu Mate:

**Add to startup group on Mate:**

* System > Control Center > Startup Applications
* Click "Add" Button
* Name: Remote Desktop
* Command Path: /usr/lib/vino/vino-server

## ROS Kinetic Dependencies & Install: 
`sudo apt install git build-essential ros-kinetic-desktop`

`sudo rosdep init`

`rosdep update`

`apt-cache search ros-kinetic` (not actual dependency)

## RealSense ROS Package Install:
* http://wiki.ros.org/librealsense#Installation_Prerequisites

` sudo apt install ros-kinetic-librealsense ros-kinetic-realsense-camera`

## TurtleBot 2i ROS Package Install
`sudo apt install ros-kinetic-turtlebot* libudev-dev ros-kinetic-find-object-2d ros-kinetic-rtabmap-ros ros-kinetic-moveit ros-kinetic-octomap-ros ros-kinetic-manipulation-msgs ros-kinetic-controller-manager python-wxgtk3.0`

## Setup TurtleBot2i Source Code & Catkin Environment

`source /opt/ros/kinetic/setup.bash`

`cd ~`

`mkdir -p ~/turtlebot2i/src`

`cd ~/turtlebot2i/src`

`git clone https://github.com/dresnerrobotics/turtlebot2i.git .`

`git clone https://github.com/Interbotix/arbotix_ros.git -b turtlebot2i`

`git clone https://github.com/Interbotix/phantomx_pincher_arm.git`

`git clone https://github.com/Interbotix/ros_astra_camera -b filterlibrary`

`git clone https://github.com/Interbotix/ros_astra_launch`

`cd ..`

`catkin_make -j2`

`goros` (script to source devel/setup.bash in turtlebot2i workspace)

## bashrc setup

* You will need to place the following at the bottom of your .bashrc file

`source /opt/ros/kinetic/setup.bash`

`alias goros='source devel/setup.sh'`

`export ROS_HOSTNAME=example.hostname`

`export TURTLEBOT_3D_SENSOR=astra`

`export TURTLEBOT_3D_SENSOR2=sr300`

`export TURTLEBOT_BATTERY=None`

`export TURTLEBOT_STACKS=interbotix`

`export TURTLEBOT_ARM=pincher`

* For ZR300 Config, replace astra with zr300

`export TURTLEBOT_3D_SENSOR=zr300`

## dialout permission
`sudo usermod -a -G dialout turtlebot`

## udev rules
`cd ~/turtlebot2i/`

`goros`

`rosrun kobuki_ftdi create_udev_rules`

`rosrun astra_camera create_udev_rules`

`cd ~/turtlebot2i/src/turtlebot2i/turtlebot2i_misc`

`gedit 99-turtlebot2i.rules`

`sudo cp ./99-turtlebot2i.rules /etc/udev/rules.d/`

## References:
* http://wiki.ros.org/kinetic/Installation/Ubuntu
* http://ubuntuhandbook.org/index.php/2016/07/remote-access-ubuntu-16-04/