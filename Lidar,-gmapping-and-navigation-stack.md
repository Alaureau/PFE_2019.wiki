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
1. Ensure that custum packages will be found
```
source ~/catkin_ws/devel/setup.bash 
```

2. The first thing to do is to [etablish a connection between the host and the rpi](https://github.com/Alaureau/PFE_2019/wiki/Master-Slave-connection). The rpi should be the ROS_MASTER_URI on both sides. Hostname should vary on each machine.
    * Command line to get your IP adress : `ifconfig`
    * Command line to open gedit : `gedit .bashrc`

3. Configure [ssh connection](https://github.com/Alaureau/PFE_2019/wiki/Master-Slave-connection) (in order to be the master with another computer)

    * When all of this is done, type `roscore` on the Rpi (new terminal). 
    * You can `Ctrl-Z` that process and type other commands if you are accessing the Rpi terminal through ssh shell connection.


4. Check if the host can see that a ROS session has been launched on the Rpi 

```
rostopic list
```
5. Now you can launch the basic functions of the robot including controller, odometry, scan and tf publishers

    * This will start nodes on the two machines.
    * You may need to change the [network machines](https://github.com/Alaureau/PFE_2019/wiki/Master-Slave-connection) in this file.

6. On the host:
```
roslaunch juliette_2dnav juliette_configuration.launch --wait
``` 

If the T-rex is not started, the controller may crash. 
So you can run it manually from the Rpi by typing `rosrun juliette_controller juliette_controller.py`


7. To teleop the robot on the host (use the keys to move the robot)

You just need to publish `geometry_msgs/Twist` message on the `/cmd_vel` topic. 

```
running teleop_twist_keyboard.
```

8. Build a static map before starting autonomous navigation
```
rosbag record -O mylaserdata /scan /tf
```

Then kill rosbag instance with `Ctrl-C`.

9. Convert it into proper map using gmapping
```
rosparam set use_sim_time true
rosrun gmapping slam_gmapping scan:=scan
```

10. On another terminal
```
rosbag play --clock <name of the bag file>
```

11. When finished, save the map
```
rosrun map_server map_saver -f <map name>
```

12. Run the navigation stack
```
roslaunch juliette_2dnav move_base.launch
```


## Conclusion:
You should now have be able to control robot with `teleop`, record a rosbag, convert the bag into a map, save the map and launch the navigation stack.

## Tips:

## References:
**Link to ROS tutorial (replace "hokuyo_node" by "urg_node")** : http://wiki.ros.org/hokuyo_node/Tutorials/UsingTheHokuyoNode