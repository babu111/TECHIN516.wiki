# Mapping & Localization

## 1. Navigation components

Before we start we need to install some dependencies (if you are using ROS Kinetic, please change the following commands into kinetic):

```bash
$ sudo apt-get install ros-noetic-dynamixel-sdk
$ sudo apt-get install ros-noetic-turtlebot3-msgs
$ sudo apt-get install ros-noetic-turtlebot3
```

We will use the turtlebot3_world and the burger model for the turtlebot3. As a set up step, you can launch both the environment and the robot with the following command in a terminal:

```bash
$ roslaunch turtlebot3_gazebo turtlebot3_world.launch
```

It is important to select the turtlebot3 model before you launch the gazebo instance. Every terminal you open, you need to add the following command before running any ROS command related to the turtlebot3. In our present case it will be "burger", but there are other models available, like the "waffle_pi".

```bash
$ export TURTLEBOT3_MODEL=burger
```

**Deliverable (review):** In the last lab, you may notice that you needed to run this command many times in new shells, but you can avoid that by adding this line to your .bashrc. What command can help you to do this?

**Solution:**
```bash
$ Fill in your solution
```

Another tool that you may set up before we start this lab section, is the RViz visualization tool. RVIZ is a ROS graphical interface that allows you to visualize a lot of information, using plugins for many kinds of available topics. With the following command you will launch an RVIZ configuration which includes the turtlebot3 model and some of its most common topics

```bash
$ roslaunch turtlebot3_gazebo turtlebot3_gazebo_rviz.launch
```

Note: you may want to make changes to the RVIZ configuration. One strongly recommended, is to use "odom" as the Fixed frame. Currently, the robot has no map to refer to. That will change in the following subsections.

### 1.1 Teleoperating the robot with the keyboard

1. First, we need to move the robot around and explore the simulated environment. We will use a teleoperation program that controls the robot by keyboard strokes, which will change the velocity values of the robot. In a new terminal launch the following:

   ```bash
   $ roslaunch turtlebot3_teleop turtlebot3_teleop_key.launch
   ```

   Now you are ready to explore how different keys make changes to linear and angular velocities.

2. You can try to figure out what is happening by checking different topics. There are multiple options for rostopic command-line tool, for example: list, echo, hz, pub. 

   **Deliverable:** Describe what happens in the terminal when you execute the following command:

   ```bash
   $ rostopic echo /cmd_vel
   ```

   **Answer:**

3. Move the robot around and observe how each key changes the velocity.

4. Another useful visualization tool allows you to gather information on the nodes that are active and how they are exchanging information through topics. rqt_graph provides a GUI plugin for visualizing the ROS computation graph. In a new terminal run:

   ```bash
   $ rosrun rqt_graph rqt_graph
   ```

   **Deliverable:** 
   1. Take a screenshot of your resulting graph (By selecting Nodes/Topics (active), with the rostopic echo /cmd_vel on).
   2. Please describe the graph. 

### 1.2 Creating a map

The very first thing you need in order to perform navigation is a **map**: a representation of the environment where your robot will navigate. A map can be created from sensor readings of the robot. For example, a robot can estimate its own position by reading from odometry. At the same time the robot try to understand the positions of surrounding physical objects with data from sensors (for example, laser sensor or camera). These information allows robots to construct maps of the environment when the robots are moving around. The process is called Simultaneously Localization and Mapping (SLAM).  

1. With the gazebo world launched (turtlebot3_world) and the teleoperation program running (make sure to terminate the RViz terminal), execute the following command to launch the mapping component:

   ```bash
   $ roslaunch turtlebot3_slam turtlebot3_slam.launch slam_methods:=gmapping
   ```

   This will use the gmapping method to acquire sensor readings and use SLAM to fuse the information and build the map of the robot's surroundings as you move. You can visualize the results as you move using the newly launched RVIZ window.
    
   Note: If your gmapping does not work, it is highly likely the installation is not correct, we need to install:

   ```bash
   $ sudo apt-get install ros-noetic-slam-gmapping
   ```

   **Deliverables:**
   1. Take a screenshot of your resulting rqt_graph (By selecting Nodes/Topics (active)).
   2. Comparing with the rqt_graph you got in the last deliverable, describe what changes for this rqt_graph.  

2. Teleoperate the robot around the room. When you have finished tracing the surroundings to complete the map, you can save it by running the following command in the terminal after finishing the gmapping launch.

   ```bash
   $ rosrun map_server map_saver -f ~/map
   ```

   Note: This command will save the map in the current home directory. You may check this with ls commands. You may want to move the file to another containing folder, if you do some of the suggested commands in the next section will need to be adjusted accordingly. 
     
   **Deliverables:**
   You can inspect the output of your mapping in the .png and the .yaml files.
   1. If there some holes between the gray and white parts of your map, can you state the reason? And how can you redo the map to have solid, thick, black lines? Note: You may have to run the mapping again and revisit those trouble areas with the teleoperation program.
   2. Take a screenshot of your final map.
   3. What is the 'occupied threshold' value?
   4. What is the 'free threshold' value?

### 1.3 Navigating the map. 2D PoseEstimate and 2DNavGoal

Robot navigation means the robot's ability to determine its own position in its frame of reference and then to plan a path towards some goal location. It means that once the robot gets a map, it need to establish its own position and orientation within the map (self-localization) in order to successfully navigate in the map. 

In this subsection we will address the localization estimation and how to navigate towards a goal in the map. Notice that this launch file requires a map file as the argument. We will provide the map that we just created.

The map that you created with gmapping is a static map. This means that the map won't be changed once you created it; it captures the environment as it is at the exact moment that the mapping process is being performed. During this assignment, we will also explore what happens when the environment changes (by adding an obstacle) and how the navigation process needs to adapt its planning process dynamically.

1. Still working with the turtlebot3_world and the teleoperation program (make sure to close the RViz window it will be relaunched), we will launch a navigation file:

   ```bash
   $ roslaunch turtlebot3_navigation turtlebot3_navigation.launch map_file:=$HOME/map.yaml
   ```
         
   Note: If it didn't work, it is highly likely we need to install dependencies:

   ```bash
   sudo apt-get install ros-noetic-dwa-local-planner
   ```

   Start moving the Robot around the room using the keyboard teleop. As you move the robot around, the green arrows represent location guesses of the robot in the map. That is, the localization algorithm calculate possible positions of the robot. The arrows will converge to the most likely location when you move the robot.
    
   **Deliverables:**
   Inspect the RViz components, different types of maps/costmaps and the topics associated with each component.
    
   1. Does sensor measurement align well with the static map you created in section 1.2?
        
2. You can help the robot localize by re-initializing its location on the map. To do that, go to the RVIZ window. Then press the button 2DPoseEstimate, go to the map, drop at the robot's location and drag the arrow in the robot's orientation (by visual approximation). The green arrows will be spread around that location. Notice how, before you provide the 2DPoseEstimate, the uniformity in shape of the turtlebot3_world affects the localization estimate.
    
   **Deliverables:**
   1. Take a screenshot of when there is a good alignment.
   2. As you teleoperate your robot using the teleop_key, describe what is happening to the green arrows (It might show as green dots, but actually they are arrows) and the reason why the green arrows have that phenomenon. 
    
3. Another feature in the RViz GUI, is the option to send Navigation goals to the robot. At this point, the teleoperation program needs to be terminated. You can command the robot by pressing the button 2DNavGoal and clicking on the map where an arrow will appear and release the mouse to provide the orientation. You can observe the planned trajectory and the robot moving towards this new location.

   Note: You need to terminate the teleop_key such that the navigation can start. 
    
   **Deliverables:**
   1. Describe the robot behaviors from the moment a navigation goal is given to the moment when the robot reaches its destination. Did the robot find any difficulties planning the route?
   2. Check the map.yaml file for costmaps thresholds (free/occupied threshold) and try to understand them and grid occupancy. Determine if the robot goes closer or farther away from the map edges as it plans its movements.
   3. What do the colors(red/blue) in the costmaps mean?
    
4. Another way to provide navigation goals is by publishing directly into the goal topic:

   ```bash
   $ rostopic pub /move_base_simple/goal geometry_msgs/PoseStamped '{header: {stamp: now, frame_id: "map"}, pose: {position: {x: <value>, y: <value>, z: <value>}, orientation: {w: <value>}}}'
   ```
    
5. Now add an obstacle (insert the pillar you previously created)
   You now have both static obstacles and a dynamic (new) obstacle that isn't part of your map. 
    
   **Deliverables:**
   1. Describe the robot behaviors from the moment a navigation goal is given to the moment when the robot reaches its destination. Did the robot find any difficulties planning the route?
   2. Compare the local costmap/global costmap to the static map in RViz. What happens to the laser readings that you visualize?
   3. Take a snapshot of the resulting rqt_graph when running the navigation portion, and highlight the nodes actively participating in moving the robot from point A to B. Comment on the type of messages being shared on which topics and the direction of communication (who is a publisher and who is a subscriber to which topic).
   4. Upload a video that shows the robot navigating to a new location using 2DNav Goal without the pillar.
   5. Upload a video that shows the robot navigating to a new location using 2DNav Goal that avoids the pillar that you inserted.
        
   Note: You can upload your videos into the google drive and share a link. Please put your link below:
        
   Your link for the videos of (g) and (h) is: 
        
   [fill in your link]