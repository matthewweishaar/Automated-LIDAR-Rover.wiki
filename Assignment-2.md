# Motor Testing
## Installing the required programs

Before starting, you should install Visual Studio Code along with the PlatformIO extension. 

IMAGE platformio

Once that is installed we need to make sure we can use the Teensy.

First, install the files and follow the steps on this page:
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


