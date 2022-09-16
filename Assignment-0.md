## ROS Node Example - Assignment 0
### Hello World

First off we will create and initialize our workspace.

All of our future assignments will be created within this workspace.

**create ros workspace**
```
cd ~
mkdir -p ros_ws/src
```

**initialize ros workspace**
```
catkin_init_workspace
```

Before continuing, we should run a few commands in a terminal to properly setup our environment.
```
# This command will add our ROS environment variables, and we should use it every time we use ROS

source /opt/ros/noetic/setup.zsh

# This next command will setup our workspace variables

source ~/ros_ws/devel/setup.zsh

# We can make our lives easier by shortening the command for future use with the following lines

# echo "source /opt/ros/noetic/setup.zsh" >> ~/.zshrc
# echo "source ~/ros_ws/devel/setup.zsh" >> ~/.zshrc

# Now every time we want to setup our environment before running in ROS we can use this command

# source ~/.zshrc
``` 

Now that our workspace is created we can create our first package.

```
catkin_create_pkg hello_world std_msgs roscpp
```

Next we move into the directory.
```
cd hello_world/src
```

Open up a text editor program and it is time to create our program file.

**Create hello_world_node.cpp in the src folder and copy-paste the following**
```
#include "ros/ros.h"
int main(int argc, char **argv){
 // Announce this program to the ROS master as a "node" called "hello_world_node"
 ros::init(argc, argv, "hello_world_node");
 // Start the node resource managers (communication, time, etc)
 ros::start();
 // Broadcast a simple log message
 ROS_INFO_STREAM("Hello, world!");
 // Process ROS callbacks until receiving a SIGINT (ctrl-c)
 ros::spin();
 // Stop the node's resources
 ros::shutdown();
 // Exit tranquilly
 return 0;
}
```

Save the file, and before we can run hello_world, we can make a couple changes to the CMakeLists.txt file if needed.

**Your architecture should look similar to this at the moment**

![](https://github.com/matthewweishaar/CPE476/blob/master/Assignment_0/images/Image0.png)

These changes should be made in the CMakeLists.txt in order to make our file into an executable.
```
## Declare a C++ executable
add_executable(hello_world_node src/hello_world_node.cpp)

## Specify libraries to link a library or executable target against
target_link_libraries(hello_world_node
  ${catkin_LIBRARIES}
)
```

We are almost ready, just a couple more commands before we are ready to run our program.
```
cd ~/ros_ws/
catkin_make
```

Assuming there are not any errors and we have been informed of our program being built, we are good to go.


To get ready to run the program, open two terminals and input the following commands.

**Terminal 1**
```
roscore
```


**Terminal 2**
```
rosrun hello_world hello_world_node
```

You should get the following results:

![](https://github.com/matthewweishaar/CPE476/blob/master/Assignment_0/images/Image1.png)
