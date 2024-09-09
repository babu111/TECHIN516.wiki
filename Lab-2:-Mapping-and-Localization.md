# 1. Teleoperation

Every robot you interact with should have functions for manually controlling it known as "teleoperation". These functions are essential for prototyping autonomous functions, testing features, and intervening when the robot doesn't behave as anticipated. Depending on the form-factor, teleoperation can be mapped to a video game controller, VR controllers, or a simple terminal script like the one we will use for the Turtlebots. 

1. Launch a Gazebo simulation to instantiate a Turtlebot to teleoperate: 

	```bash
	ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
	```

2. Open a new terminal and start Rviz to inspect visual information from the Gazebo Turtlebot. You will need to add the robot model and change the frame to "odom".

	```bash
	ros2 run rviz2 rviz2
	```

3. Open another terminal and run the following command to start teleoperating the robot:

	```bash
	ros2 run turtlebot3_teleop teleop_keyboard
	```

4. You can inspect what is happening inside of ROS by checking different topics. There are many tools for inspecting topics like Rviz, rqt, and terminal commands like `ros2 topic <list / echo / hz / info / etc.>`

	**Deliverable 1.1:** Describe what happens when you execute the following command:

	```bash
	ros2 topic echo /cmd_vel
	```

5. Move around the robot and observe how each key changes the velocity.

6. Echoing topics is a great way to understand what is happening at a low level within the system. Rqt is a better tool for understanding the system as a whole. Launch rqt and bring up the node graph. In the node graph, in the top-left drop-down menu choose "Nodes/Topics (all)".

	```bash
	rqt
	```

	**Deliverables**
	
	**1.2:** Take a screenshot of the graph and include it in your lab report.
	
	**1.3:** Describe the graph.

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