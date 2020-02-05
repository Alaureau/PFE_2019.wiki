# Tuto ROS - Lidar, gmapping and navigation stack


## Objective:
This tutorial explains how to control the robot with a keyboard command (teleop) on the remote computer. Once this control is established, this tutorial explains how to register a rosbag and then convert it into a map (using LIDAR). 

## Requirements:
* Two Linux pc with ROS
* A local network (connection between the host and the rpi)
* Package dependencies on the Rpi:
    * urg_node
    * juliette_tf
    * juliette_controller
    * juliette_odom
* On the host computer:
    * juliette_controller
    * juliette_2dnav
    * teleop_twist_keyboard
    * move_base
    * map_server
    * acml


## Steps:
1. The first thing to do is to [etablish a connection between the host and the rpi](https://github.com/Alaureau/PFE_2019/wiki/Master-Slave-connection). The rpi should be the ROS_MASTER_URI on both sides. Hostname should vary on each machine.
    * Command line to get your IP adress : `ifconfig`
    * Command line to open gedit : `gedit .bashrc`

2. Write these three lines (at the end of the bashrc) in "Master" side
```
export ROS_MASTER_URI = http://localhost:11311
export ROS_HOSTNAME=<IP_master>
export ROS_IP=<IP_master>
```

3. Write these three lines (at the end of the bashrc) in "Slave" side
```
export ROS_MASTER_URI = http://<IP_master>:11311
export ROS_HOSTNAME=<IP_slave>
export ROS_IP=<IP_slave>
```
4. Establish a ssh connection (to telecontrol the Master) : open a new terminal
```
ssh <ROS_HOSTNAME>@<IP_master>
```
## Conclusion:
You should now have established a connection between your ROS instance and you should be able to remotely run rosnode from the slave with the ssh connection

## Tips:

## References:
**Link to ROS tutorial (replace "hokuyo_node" by "urg_node")** : http://wiki.ros.org/hokuyo_node/Tutorials/UsingTheHokuyoNode