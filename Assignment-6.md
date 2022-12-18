# Finishing the robot
## Setting up Jetson Nano and Host Machine

First we are going to make sure we have a connection with our host machine.

Use the _ifconfig_ command on both your host machine and the Jetson Nano and take note of both inet ip addresses.

Open this file on the Jetson Nano
```
nano ~/.bashrc
```

Add the following lines
```
export ROS_IP=[JETSON_IP]
export ROS_MASTER_URI=http://[JETSON_IP]:11311
```

Save and do
```
source ~/.bashrc
```

Do the same set of instructions on the host machine except edit the following lines.
```
export ROS_IP=[HOST_IP]
export ROS_MASTER_URI=http://[JETSON_IP]:11311
```

## Testing the Wheels

```
roscore #Terminal 1
roslaunch nox nox_bringup.launch #Terminal 2
rostopic pub /cmd_vel geometry_msgs/Twist -r 10 -- '[2.0,0.0,0.0]' '[0.0,0.0,0.0]' #Terminal 3
```

## Lidar Testing

```
roslaunch rplidar_ros rplidar.launch
```


## Joystick

Install teleop
```
sudo apt-get install ros-noetic-teleop-twist-keyboard
```

Test keyboard controls
```
rosrun teleop_twist_keyboard teleop_twist_keyboard.py
```



## Final Construction

### Bottom level

IMAGE_FIRSTLEVEL

Description of bottom

### Middle level

IMAGE_SECONDLEVEL

Description of middle

### Top level

IMAGE_THIRDLEVEL

Description of top

### Operation

[![Working Demo](https://img.youtube.com/vi/0WdFH4JEdvY/0.jpg)](https://www.youtube.com/watch?v=0WdFH4JEdvY)