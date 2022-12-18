# ROS component implementation

## Motor encoder

No two wheels are exactly the same, to account for this we are going to use the motor encoder to test how many "ticks" each wheel has on a full rotation so this can be used in future programs to account for error and correct.

### Wiring

This is the layout of the pins.

![](https://github.com/matthewweishaar/CPE476/blob/master/Assignment_4/motor_encoder.PNG)

We are going to be connecting A and B to the appropriate pins on our motor driver board. 

Encoder A and B pins for the right wheel go on 5 and 6 on the Teensy while the Encoder A and B pins for the left wheel will be connected on 7 and 8 pins on the Teensy.

Connect the Encoder plus and minus pins wires to 5V and GND connections respectively.

Once that is finished, go to the GitHub and download the file.
```
https://github.com/venki666/CpE476_demos/tree/master/2022/robot-firmwares/wheel_Claibration_Test
```

Run wheel calibration in order to find out the amount of ticks each wheel is. Do this by running and programming the Teensy and manually turning the wheel a full 360 degrees and then mark down the resulting number. For the wheels provided, my numbers were 147 for the right wheel and 148 for the left.

## BNO055 IMU

### Wiring

In this step we are going to interface the BNO055 IMU with our Teensy 4.1 so we can detect the orientation and acceleration of our rover for calibration.

We will first connect our BNO055 IMU board to our Teensy.

Using 5 female to female wires, connect 3.3V to 3.3V, GND to GND, SDA to SDA, SDL to SDL, and ADR to GND.

### Setting up the IMU

Clone this repository into the ros_ws and catkin_make:
```
http://wiki.ros.org/ros_imu_bno055
```

After that open a few terminals and do the following commands.
```
roscore

roslaunch ros_imu_bno055 view_imu.launch

rviz
```

### Rviz

In order, this will initiate ros, start the IMU to collect data and be viewed, and open rvis in order to visualize the data to make sure it is working correctly.

The rviz command should have opened the rviz program. We will change Fixed Frame to 'map', go to the bottom left and click "Add". Scroll all the way down in the window created and select "imu". Once there click the new drop down menu and change the topic to /dev/raw/

Once this is done an arrow should appear that, if done correct, should mimic the direction the board is facing.