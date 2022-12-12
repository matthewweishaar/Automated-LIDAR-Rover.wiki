# Turtlesim PI vs PID
## Setting up Turtlesim

Install turtlesim
```
sudo apt-get install ros-noetic-turtlesim
```

Run ROS in one terminal
```
roscore
```

Run turtlesim in another terminal
```
rosrun turtlesim turtlesim_node
```

## Difference between PI and PID

A PI controller, or Position Integral controller, is used in cases where we want to avoid gradual disturbances adding up over time in a system. These are used to reduce the overall error and provides a more reliable result.

A PID controller, or Position Integral Derivative controller, is the most general form of controller that can be used in all varieties of controller cases. While this type of controller can achieve the same job a PI controller achieves, this controller would more often be used in more complicated processes. 
