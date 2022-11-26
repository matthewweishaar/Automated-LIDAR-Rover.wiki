# Motor Testing
## Installing the required programs

Before starting, you should install Visual Studio Code along with the PlatformIO extension. 

IMAGE platformio

Once that is installed we need to make sure we can use the Teensy.

Install Teensyduino.

Then, install the files and follow the steps on this page:
```
https://www.pjrc.com/teensy/loader_linux.html
```

Once that is installed you should be able to see the Teensy loader, this will pop up every time 
we try to program the Teensy.

IMAGE teensy

## Hardware Setup

After that is up and running we will wire our setup in order to test the wheels.

We will need the Teensy, the motors, and a motor driver board.

Once finished, it should look something like this:

IMAGE robot

Be careful with the connections as we do not want to fry the Teensy.

Also, in order to connect the Teensy, make sure you have a USB with data transfer capabilities as the average
phone charger will not work and you will have a lot of heartache trying to get the Teensy to function.

## Software

In order to run our code we need to setup our project.

Create a project by accessing the PlatformIO icon on the right and selecting "New Project"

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
    motor.dcMotorRun(MOTOR_CHA, -255);
    motor.dcMotorRun(MOTOR_CHB, -255);
    //delay(900);

    // brake
    //Serial.println("brake");
    //motor.dcMotorBrake(MOTOR_CHA);
    //motor.dcMotorBrake(MOTOR_CHB);
    //delay(1000);

    // drive 2 dc motors at speed=200, anticlockwise
    //Serial.println("run at speed=-200");
    //motor.dcMotorRun(MOTOR_CHA, 200);
    //motor.dcMotorRun(MOTOR_CHB, -200);
    //delay(1000);

    // stop 2 motors
    //Serial.println("stop");
    //motor.dcMotorStop(MOTOR_CHA);
    //motor.dcMotorStop(MOTOR_CHB);
    //delay(1000);
}
```




