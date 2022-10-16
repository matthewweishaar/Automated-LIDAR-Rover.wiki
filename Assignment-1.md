## Using Simulator and Controller Nodes to reach a goal
### Simulator

In this assignment we will be making use of the subscriber and publisher features present in ROS.

In the simulator node we will be calculating the pose using the velocity, which can be updated using the following command in ROS:
```
rostopic pub -r 10 cmd_vel geometry_msgs/Vector3 x y z
```

s