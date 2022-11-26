# Motor Testing
## Installing the required programs

Before starting, you should install Visual Studio Code along with the PlatformIO extension. 

![](https://github.com/matthewweishaar/CPE476/blob/master/Assignment_2/Images/platformio.png)

Once that is installed we need to make sure we can use the Teensy.

Install Teensyduino.

Then, install the files and follow the steps on this page:
```
https://www.pjrc.com/teensy/loader_linux.html
```

Once that is installed you should be able to see the Teensy loader, this will pop up every time 
we try to program the Teensy.

![](https://github.com/matthewweishaar/CPE476/blob/master/Assignment_2/Images/teensy.png)

## Hardware Setup

After that is up and running we will wire our setup in order to test the wheels.

We will need the Teensy, the motors, and a motor driver board.

Once finished, it should look something like this:

![](https://github.com/matthewweishaar/CPE476/blob/master/Assignment_2/Images/robot.jpg)

Be careful with the connections as we do not want to fry the Teensy.

Also, in order to connect the Teensy, make sure you have a USB with data transfer capabilities as the average
phone charger will not work and you will have a lot of heartache trying to get the Teensy to function.

## Software

In order to run our code we need to setup our project.

Create a project by accessing the PlatformIO icon on the right and selecting "New Project"

### Code

Name this project Motor_Test, select Teensy 4.1 as the device, Arduino Framework, and paste the following code into main.cpp
```
#include <Arduino.h>

#include "Grove_Motor_Driver_TB6612FNG.h"
#include <Wire.h>

MotorDriver motor;

void setup() {
    // join I2C bus (I2Cdev library doesn't do this automatically)
    Wire.begin();
    Serial.begin(9600);
    motor.init();
}

void loop() {
    // drive 2 dc motors at speed=255, clockwise
    Serial.println("run at speed=255");
    motor.dcMotorRun(MOTOR_CHA, 255);
    motor.dcMotorRun(MOTOR_CHB, 255);
    delay(900);

    // brake
    Serial.println("brake");
    motor.dcMotorBrake(MOTOR_CHA);
    motor.dcMotorBrake(MOTOR_CHB);
    delay(1000);

    // drive 2 dc motors at speed=200, anticlockwise
    Serial.println("run at speed=-200");
    motor.dcMotorRun(MOTOR_CHA, 200);
    motor.dcMotorRun(MOTOR_CHB, -200);
    delay(1000);

    // stop 2 motors
    Serial.println("stop");
    motor.dcMotorStop(MOTOR_CHA);
    motor.dcMotorStop(MOTOR_CHB);
    delay(1000);
}
```
Edit the platformio.ini by adding the following line based on the port the Teensy is plugged into:
```
upload_port = /dev/ttyACM0
```

If all is working correctly we will be able to upload our code onto the Teensy by choosing "Upload" on the bottom left of Visual Studio.

[Motor Example](https://youtube.com/shorts/ca3uR1HsBI4)

This code will move the setup backward, stop it, move it forward, stop it, then repeat.

Keep in mind with our current setup negative values will move us forward while positive values will move backwards.

We can alter how it will move, such as giving it a square motion with the following alteration to the third block
```
//this will turn the robot in place, one wheel moves forward while the other moves back
motor.dcMotorRun(MOTOR_CHA, 200); 
motor.dcMotorRun(MOTOR_CHB, -200);
delay(1000);
```

We can also make the robot move in circles by making one wheel move slower than the other
```
//one wheel moves slower causing the robot to move in a circular motion
motor.dcMotorRun(MOTOR_CHA, -200);
motor.dcMotorRun(MOTOR_CHB, -100);
delay(1000);
```

