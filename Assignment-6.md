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

After doing this you can remotely connect to your Jetson Nano from your host machine using this command and entering the Jetson Nano password if applicable. (If installed from [Assignment 5](https://github.com/matthewweishaar/CPE476/wiki/Assignment-5) the password will be "jetson").
```
ssh jetson@[JETSON_IP]
```

Once set up we can set the Jetson Nano to do a lot of the heavy lifting for all elements of ROS that would not need a graphical output. The Jetson Nano would not be impeded by having to display a GUI and would be free to allocate all resources into ROS execution.

## Testing the Wheels

First off be sure to correctly connect the encoder as mentioned in [Assignment 4](https://github.com/matthewweishaar/CPE476/wiki/Assignment-4)

![](https://github.com/matthewweishaar/CPE476/blob/master/Assignment_6/motor_encoder.PNG)

```
roscore #Terminal 1
roslaunch nox nox_bringup.launch #Terminal 2
rostopic pub /cmd_vel geometry_msgs/Twist -r 10 -- '[2.0,0.0,0.0]' '[0.0,0.0,0.0]' #Terminal 3
```

Below is a demonstration of the wheels turning properly

[![Wheel Test](https://img.youtube.com/vi/ca3uR1HsBI4/0.jpg)](https://youtube.com/shorts/ca3uR1HsBI4)

## Lidar Testing

Let's test our Lidar in order to make sure it is scanning accurately and can be used in our mapping program.

After it is properly connected to the laptop we can use the following command to run it.

```
roslaunch rplidar_ros rplidar.launch
```

We can visualize this scan data by opening rviz on our host machine by typing _rviz_ into the terminal and inputting the following settings.

![](https://github.com/matthewweishaar/CPE476/blob/master/Assignment_6/rviz_settings.png)

If working properly, it will result in the following visual, move the Lidar around 

[![RPLIDAR Scan Demo](https://img.youtube.com/vi/dv4cDbLnFnI/0.jpg)](https://youtube.com/shorts/dv4cDbLnFnI)

If there any issues such as a buffer overflow error, it can be fixed with the following command
```
sudo chmod 777 /dev/ttyUSB0
```


## Movement Options

### Keyboard

Install teleop
```
sudo apt-get install ros-noetic-teleop-twist-keyboard
```

Test keyboard controls
```
rosrun teleop_twist_keyboard teleop_twist_keyboard.py
```

![](https://github.com/matthewweishaar/CPE476/blob/master/Assignment_6/teleop_keyboard.PNG)

### Joystick

Another possible method of control to move the rover is to use a joystick. This will have a few more steps to get working but will be able to give more accurate movements with a larger range of motion.

First off we need to be able to connect the controller through Bluetooth to our host machine if capable. We will be using a PS4 controller in our demonstration.

To be able to connect the controller, you need to hold the SHARE button and then while still holding that button, hold the PS button until the top starts flashing, the buttons are highlighted below.

![](https://github.com/matthewweishaar/CPE476/blob/master/Assignment_6/ps4_bt_connect.PNG)

Once connected properly, we can install the software needed in order to accept commands from the controller into ROS.
```
sudo apt-get install ros-noetic-teleop-twist-joy
```

We can test the joystick by running the following
```
rosrun joy_teleop joy_teleop.py
rosrun joy joy_node dev:=/dev/input/js0
```

## Final Construction

### Bottom level

![](https://github.com/matthewweishaar/CPE476/blob/master/Assignment_6/bottom_level.png)

On the first level there is the motor driver, Teensy, DC to DC converter to step the voltage from 7.2V to 5V to be used with the Jetson Nano, board to spread the 5V for other uses, and on the bottom there are the motors and encoders along with the battery bank outputting 7.2V.

### Middle level

![](https://github.com/matthewweishaar/CPE476/blob/master/Assignment_6/middle_level_side.png)
![](https://github.com/matthewweishaar/CPE476/blob/master/Assignment_6/middle_level_top.png)

The middle level is dedicated to the Jetson Nano and any periphery connected to it. 

### Top level

![](https://github.com/matthewweishaar/CPE476/blob/master/Assignment_6/top_level.png)

On the top level there is the Slamtec RPLIDAR unit unobstructed for accurate scanning.

### Power-on Demonstration

Below is a video that demonstrates how the battery pack powers the entire system, eliminating the need for any plugs connecting to the wall or to a laptop, the rover is now completely portable as long as it is within internet range.

[![Demo of complete construction](https://img.youtube.com/vi/-GP1RlvNkgg/0.jpg)](https://youtube.com/shorts/-GP1RlvNkgg)

### Operation

In order to get the rover working, we will be using files from [this](https://github.com/venki666/CpE476_demos) GitHub, specifically the [nox](https://github.com/venki666/CpE476_demos/tree/master/2022ros_ws/nox) folder to run and grab launch files from.

Be sure to install hector slam using the following command
```
sudo apt-get install ros-noetic-hector-slam
```

In the below video we have a demonstration of the robot moving along with the mapping function. It showcases the following code being executed along with a visual demonstration of a couple movement commands mapping the area.

```
# Code ran in the video
roslaunch nox nox_bringup.launch #allow for motor control and rplidar initialization
rosrun teleop_twist_keyboard teleop_twist_keyboard.py #allow for wheel control through keyboard
roslaunch hector_slam_launch tutorial0.launch #launches rviz with mapping functionality
```

[![Working Demo](https://img.youtube.com/vi/0WdFH4JEdvY/0.jpg)](https://www.youtube.com/watch?v=0WdFH4JEdvY)

The map should look something like this

![](https://github.com/matthewweishaar/CPE476/blob/master/Assignment_6/map.PNG)