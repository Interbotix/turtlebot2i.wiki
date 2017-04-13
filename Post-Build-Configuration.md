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