# 1. Gazebo introduction

Working in simulations is a very common way to prototype robotic applications. Simulations allow you to play out a huge array of scenarios without needing to organize them in the real world. This allows for iterative testing in potentially dangerous situations like autonomous navigation and human-robotic interactions. Simulations allow you to generate huge amounts of data quickly for reinforcement learning and AI applications. It also allows you to focus on software and controls without worrying about the underlying hardware. This best practice allows teams to work in parallel on the many facets of robotic applications. Common simulation platforms include Unity, Unreal Engine, Nvidia Omniverse, and Gazebo. Gazebo is the default simulation environment for ROS so that is what we will begin with. Many of the same lessons apply to the other platforms.

Begin by installing gazebo for ROS2 Humble: 

```bash
sudo apt update && sudo apt install -y ros-humble-gazebo-*
```

Execute the following line in a terminal to open a demo simulated environment:

```bash
ros2 launch gazebo_ros gazebo.launch.py world:=worlds/cafe.world
```

If the environment doesn't launch for you, you may need to run this script to set some environment variables:

```bash
. /usr/share/gazebo/setup.sh
```

you can add this to your `.bashrc` to avoid re-running this in every terminal:

```bash
echo ". /usr/share/gazebo/setup.sh" >> ~/.bashrc
source ~/.bashrc
```

As you may see in this example, Gazebo simulates a cafe with different objects, from simple shapes to complex models that are governed by dynamic and static properties as well as physics constraints. Now let's add a robot. 

### 1.1 Spawning a robot in Gazebo

This method uses a small python script called spawn_model to make a service call request to the gazebo_ros ROS node (named simply "gazebo" in the rostopic namespace) to add a custom URDF into Gazebo. The spawn_model script is located within the gazebo_ros package. Open a new termianl and use this script in the following way:

```bash
ros2 run gazebo_ros spawn_entity.py -entity TURTLEBOT3_MODEL -file $(ros2 pkg prefix turtlebot3_description)/share/turtlebot3_description/urdf/turtlebot3_burger.urdf -x 0 -y 0 -z 1
```

**Note**: Normally, we can take advantage of the `ros2 launch` command as we are loading the gazebo world, and add the robot spawning portion to the launch file.

### 1.2 Creating object models in Gazebo

1. You can add additional objects and shapes into your simulated environment. On the top of the right panel, click on the cylinder shape to add a pillar object into the world. When you right-click on the object you can modify its properties, like dimension and the collision area. Select edit model, the open link inspector. In both the visual and collision tabs, add the following dimensions in the Geometry section: radius = 0.25m, length = 1m. An illustration is shown below:

![image](https://github.com/user-attachments/assets/69d06c1b-7422-40ae-b3c6-68548c84442f)

2. Once you have created your pillar model, you can save it. This will allow you to insert the object with its customized properties in new worlds. If you open this folder you will see a new folder called like the object you created, and it will contain two files: model.config and model.sdf

**Deliverable: Take a screenshot of the modified cafe.world with your pillar in it.**

# 2. Setting up the working environment

First, we want to set up the simulation environment to work with the turtlebot3. The robot needs to either be connected in simulation or in the real world for information to be registered in ROS. 

1. Select the turtlebot3 model to be burger and use the 'ros2 launch' command to spawn a gazebo world with a turtlebot3 in it. 

    ```bash
    export TURTLEBOT3_MODEL=burger
    ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
    ```

2. Open a new terminal and try to visualize the robot and its sensors in RViz. RViz is not a simulation environment. It is a tool for inspecting and visualizing information from different topics and parameters. For example, it can be used to visualize sensor data, robot body positions, planned paths, etc.

    ```bash
    ros2 run rviz2 rviz2
    ```

3. Information has to be added manually to the default RViz configuration. Click on the add button, select "RobotModel" and add it to the RViz panel. Click on the drop down arrow next to "RobotModel" and find the "Description Topic" sub field. Click to the right of that field to select the ROS topic to visualize data from. Finally set the "Fixed Frame" of RViz to "base_link" in order to set the transformation relationship between the robot's body and the RViz grid. 

   Note: At this point, you will find errors related to failure to map from odom to base_link, wheel_right, wheel_left.
   If you take a closer look at the launch file for the gazebo world, and inspect what nodes are brought up by it, you will realize that the robot that has been spawned is only the footprint of one. To interact with variables like velocity of sensor information, we need to bring up all the necessary topics and nodes through the robot_state_publisher.

4. In another terminal, type the following command to open the rqt which is another GUI for inspecting various aspects of ROS. There are many plugins available (and you are more than welcome to make new ones yourself). Select "Plugins" from the top menu bar options, then select "Visualization" and "TF Tree". If you don't see this option you may need to [download additional plugins yourself](https://docs.ros.org/en/humble/Concepts/Intermediate/About-RQt.html). You will notice there is only a transformation between the /odom reference frame and the /base_footprint. The latter represents the point on the floor where the robot is supposed to occupy.

   ```bash
   rqt
   ```

5. In a new terminal you will bring up a full robot model with all its transformations. 

   ```bash
   ros2 launch turtlebot3_bringup turtlebot3_state_publisher.launch.py
   ```

   After that, you can retry the rqt_tf_tree command and expect to see the following:

![image](https://github.com/user-attachments/assets/f49df324-f19b-4071-ad98-8692eb054c49)

Now that the robot is fully brought up and functioning in simulation, we will go through the examples available with the turtlebot3 package.

**Deliverables:** include screenshots of your rqt graph and the turtlebot inside of RViz.

# 3. Running turtlebot3 examples

You have spawned the robot in a Gazebo simulation, just in case you closed them, you need to open two terminals and type:

For one terminal:
```bash
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
```

For another terminal:
```bash
ros2 launch turtlebot3_bringup turtlebot3_state_publisher.launch.py
```

Then explore the different examples available from the turtlebot3 metapackage. Additional information can be found in this link:

https://emanual.robotis.com/docs/en/platform/turtlebot3/basic_examples/#basic-examples

1. Move using Interactive Markers: this example uses input coming from rviz. An overlayed marker consisting of arrows and a ring surrounding the robot's position are used to modify the cmd_vel topic with linear and angular velocity changes. **Note**: you need to add the interactive markers to the panel.

   ```bash
   roslaunch turtlebot3_example interactive_markers.launch
   
   rosrun rviz rviz -d `rospack find turtlebot3_example`/rviz/turtlebot3_interactive.rviz
   ```

   As you manipulate the interactive markers in rviz, you may be able to use new terminals to inspect the active nodes and topics (through rqt_graph) or to echo the changes done to the cmd_vel topic (rostopic echo /cmd_vel) as you visualize both in rviz and gazebo the result of these interactions.

   **Deliverables:** 
   1. Take a screenshot of the resulting rqt_graph.  
   2. What information is flowing between the nodes?  
   3. Describe, in detail, what this information is used for within the robot.
   4. Describe the resulting behavior of the robot when you use either the arrows or the ring on the interactive marker. Copy one of the echo messages for velocity.

2. Point Operation: in this example the user specifies an input corresponding to x | y | z. The first two numbers are distance numbers and the third is an angle value ( -180 to 180), referenced to the world origin in Gazebo (the robot spawned in the origin (0 | 0 | 0). The symbol | represents a space bar character, a correct command for the robot would be "1 1 90".

   ```bash
   roslaunch turtlebot3_example turtlebot3_pointop_key.launch
   ```

   Tip: You can reset the robot's position to its original pose in Gazebo:
   Edit -> Reset Model Poses (Ctrl + Shift + R)

   **Deliverables:** 
   1. Give the robot a command to reach the point x: 1 y: 1.5 w: -90. Describe how the robot is reaching the goal and what do you observe while watching the robot. Does it match position and orientation at the same time? Or does it do it in a specific sequence?
    
   2. Edit the initial position of the robot to be different from the origin (x:0 y:0 w:0) using the Gazebo interface. Run the same command as before to reach the point x:1 y:1.5 w:-90.
      1. Describe the motion of the robot and with respect to which reference frame (the world's on Gazebo or its own reference frame).
      2. Determine the transformation between the Gazebo origin and the robot's new initial position. How would the instruction look (x: <value> y: <value> w: <value>) if it was from the robot's own reference frame.
         Tip: you can use vector representation or a diagram.
      3. Discuss the relevance of absolute and relative transformations.

3. Patrol: this example requires to run two nodes, a server and a client. The client can run through roslaunch; the server node through the rosrun command. In the client terminal, the user can specify a command to determine the mode of patrol (square, triangle, circle), the distance parameter (side or radius), and the number of cycles in the patrol pattern.

   ```bash
   roslaunch turtlebot3_example turtlebot3_client.launch
   
   rosrun turtlebot3_example turtlebot3_server
   ```

   **Note**: These patrolling movements are performed using odometry information to know how much the robot has moved. Notice the accumulation of inaccuracy in the patrol shape as the distances or the number of cycles are larger.

   **Tip**: In the event of colliding with the environment in Gazebo, you can reset the robot's position Edit -> Reset Model Poses (Ctrl + Shift + R)

   **Deliverables:**
   1. Inspect the code for the turtlebot3_server node:
      1. What are the topics used in the subscribers of the code and what are the message types?
      2. Where is the data used in the code?
   2. Describe how the code can perform different shapes (turn different angles). How is the information from the sensors used?

# 4. Sensors

In this section, we will take a closer look at the information coming from odometry and the LiDAR sensor. We will use the patrol example and create a node which subscribes to the /odom topic to plot the position of the robot throughout the patrol behavior. Additionally, we will create a new node that subscribes to the /scan topic, and moves the robot towards an object that is close by.

### 4.1 Creating nodes to visualize sensor data from the odometry topic

Create a node to subscribe to the odometry topic to create an x-y plot of the robot's reported position. You will find a plot_odom.py file in the lab1 folder. This code is currently incomplete. You will need to fill out the TODOs to make it work. You may need to move the file to a ros package (recommended turtlebot3_examples/nodes) and make the file to be executable before rosrunning it (using the chmod +x command in the terminal). 

**Tip**: You may need to install the necessary packages to run the plot_odom.py file correctly.

```bash
sudo apt install python-numpy python-matplotlib
```

**Deliverables:**
1. Run your patrol example to complete one cycle of 1m square. (the parameters to fill in the client program would be: s 1 1)
   1. Describe the behavior of the robot in terms of inaccuracies associated with the odometry. What do you observe about the ending position and orientation of the robot?
   2. How does the shape traversed by the robot compare to the original square input instructions?
   3. In your own words, describe what portion of the movement is creating the most inaccuracies. 
   4. Save the x-y plot and include it in your write-up.
2. Select one of the shapes for patrol, and run it with a number of cycles greater than 1 (e.g. t 1 3). Discuss your observations of accumulation of errors and its impact in the shape of the patrol.
   1. Before you input the parameters to the client program, open a new terminal and record a rosbag containing the information from relevant topics. You will upload this file with your assignment submission.
      ```bash
      rosbag record /odom /cmd_vel /tf /scan -O <your_name>_patrol.bag
      ```
   2. Save the x-y plot and include it in your write-up.