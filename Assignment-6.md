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

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/JlLUp8I7qOo/0.jpg)](https://www.youtube.com/watch?v=JlLUp8I7qOo)

## Lidar Testing

## Joystick

## Final Construction


