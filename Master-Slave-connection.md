# Tuto ROS - Network configuration to establish a Master/Slave connection


## Objective:
Setup a connection between to ROS instance as master and slave.  
In our project, the Raspberry Pi 4 is defined as "master" and the host (remote computer) is the "slave".

## Requirements:
* Two Linux pc with ROS
* A local network

## Steps:
1. Open terminal on both computers : Master & Slave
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
Write at the end of the `gedit .bashrc`
```
export ROSLAUNCH_SSH_UNKNOWN=1
```
## Conclusion:
You should now have established a connection between your ROS instance and you should be able to remotely run rosnode from the slave with the ssh connection

## Tips:

## References:
**Link to youtube tutorial** : [https://www.youtube.com/watch?v=1KOrXSEDQ3k](https://www.youtube.com/watch?v=1KOrXSEDQ3k)