# 1. Connecting to the Physical Robot

Now that you have worked with the robot in simulation and understand how to teleop it, you are now ready to work with the real physical robot! There are a couple additional steps required for ROS to work across different computers. Follow the steps below to control the Turtlebot's Raspberry Pi from your laptop:

1. Your laptop and the robot need to be on the same network. This should not be a problem here as both should be on either the UW or UW MPSK networks (which can communicate with each other). 

2. SSH into the robot. "SSH" stands for "Secure SHell protocol" and is a great tools for securely connecting to other computers to sign in and execute terminal commands. Connect using the following command:

	```bash
	ssh <username>@<ip_address>
	```

	Note: this information should be present on the robot.
	
	You will be prompted to sign in using the remote username's password. There are many tools to manage many terminals remotely and save your session when you disconnect including [tmux](https://github.com/tmux/tmux/wiki) and [VS Code's remote explorer extension](https://learn.microsoft.com/en-us/training/modules/develop-on-remote-machine/). Neither will be taught in class, but will make using robots easier moving forward.

3. All terminal sessions should use the same `ROS_DOMAIN_ID` environment variable. This can be easily accomplished by adding the variable in your `.bashrc`.

	```bash
	export ROS_DOMAIN_ID=30
	```

	Note: this variable will not carry across terminal sessions if you only paste it into the terminal. Use your [favorite editor](https://www.vim.org/) to edit your `.bashrc` file.

	Normally, this would be enough for ROS on different computers to communicate. In this case, everyone could use a different ID to ensure that your ROS nodes do not conflict with each other. 

	However, due to UW's network firewalls, ROS nodes will still not be able to find each other using this strategy. For this reason, we will set all IDs to 30, and follow the next step to communicate with the robot.

4. You will need to run a "fast DDS discovery server" for ROS nodes to be able to connect across devices. You can learn more about discovery servers in the [official documentation](https://docs.ros.org/en/humble/Tutorials/Advanced/Discovery-Server/Discovery-Server.html). If you don't understand everything there, don't worry, all you need to do is run the following commands:

	You will need to know the IP address of your laptop. Check the IP with:

	```bash
	ifconfig -a
	```

	The IP address should be under the "wlp" section. Write this number down for reference later.

	On you laptop, start the discovery server with:

	```bash
	fastdds discovery --server-id 0
	```

	Now, all the terminal sessions you want to communicate will need to reference that discovery server. Add the following line to the `~/.bashrc` of your computer and the robot's. 

	Note: the robot will probably already have this line instructing it to connect to someone else's computer. Overwrite this line with your own to avoid conflicts. 

	```bash
	export ROS_DISCOVERY_SERVER=<ip_of_your_laptop>:11811
	```

5. ROS nodes should now be able to discover each other across devices. Test this by echoing a topic before proceeding with more complex commands. 

6. In order for the Turtlebot to receive and interpret commands, you must start the bringup launch file on the Turtlebot:

	```bash
	ros2 launch turtlebot3_bringup robot.launch.py
	```


# Physical Implementations and Introduction to Control

## 1. Sensor inaccuracies in the physical robot

### 1.1 Connecting to the physical robot

Connecting to the physical robot according to the instructions in the slides. 

### 1.2 Errors in odometry in real world operation

In this section, we will use the patrol example that we have explored in the Lab1 again so as to compare the odometry performance between simulation and real world implementation. We will use the nodes and code created in Lab1 to visualize data from the /odom topic.    

**Deliverables:**

1. Run the patrol example with the following parameters: square length 0.8m and 1 iteration. In an additional terminal run the plot_odom.py file.

   ```bash
   $ roslaunch turtlebot3_example turtlebot3_client.launch
   
   $ rosrun turtlebot3_example turtlebot3_server
   ```

   a. Make notes about robot behaviors: do the wheels turn at the same rate when moving forward? Were the 90 degree turns accurate? Does the robot return to the starting position?
   b. Plot the x-y position of the robot against the "ground truth" and take a screenshot.
   c. Compare the graph to the one obtained in Lab1. Mention differences. Are odom errors larger or smaller? Mention what can be influencing the results.
    
2. What can be done to improve the accuracy of sensor data or to get better estimation of robots' positions and orientations?

### 1.3 Errors in laser readings in real world operation

In this section, we will go through the mapping procedure followed in Lab2, and store the /scan topic data into a rosbag. We will compare the gmapping results in the real world against the ones obtained in the simulation.

1. Make sure the physical turtlebot is operational and placed correctly, in the environment you want to map. Move the robot to the right bottom corner of the map. 

![image](https://github.com/user-attachments/assets/f9476d9e-fd6b-4165-962d-1c12ce61f094)

   [Image: Start Position Indication]
    
   As a reminder the command line to launch the mapping is as follows:
   ```bash
   $ roslaunch turtlebot3_slam turtlebot3_slam.launch slam_methods:=gmapping
   ```
   Note: you will need to run the teleoperation program to go through the map.
   ```bash
   $ roslaunch turtlebot3_teleop turtlebot3_teleop_key.launch
   ```

2. Additionally, before you start teleoperating the robot, record a rosbag file with the following topics.
   ```bash
   $ rosbag record /odom /scan /cmd_vel /tf -O physicaltb3_map.bag
   ```
    
3. When you have finished tracing the surroundings to complete the map, you can stop the bag file recording and save the resulting map by running the following command in the terminal before finishing the gmapping launch.
   ```bash
   $ rosrun map_server map_saver -f ~/gix_map
   ```

**Deliverables:**

1. Inspect the resulting files of the maps: the one obtained in the simulation and the one from the physical implementation. Attach screenshots of both pgm files. Mention differences between the results obtained in the simulation and the real world in terms of: thickness of the edges, additional shapes outside of the intended map area, differences in parameter values found in the .yaml file.
    
2. Use that map you just created and launch the navigation example in Lab2. Return the robot to the start position on the physical map. You may want to use that spot to give a 2DPoseEstimate as your starting position.
   ```bash
   $ roslaunch turtlebot3_navigation turtlebot3_navigation.launch map_file:=$HOME/gix_map.yaml
   ```
   a. Set a 2DNavGoal on the map that is close to this area.

    ![image](https://github.com/user-attachments/assets/1cb7c209-fbc9-4e23-9ac2-80ff3297e89d)

    [Image: 2DNavGoal Position Indication]
        
    What happens when a 2D navigation goal is provided? How long (time) does it take for your robot to plan and reach the goal?

   b. How close did the robot get to the goal (distance from the goal)?
   c. Discuss your observations. These should include quantitative and qualitative components. You may rely on comparisons based on the concentric rings shown around the goal, or you may reference your comparisons to the robot's interpretation of the world.

3. Submit your recorded rosbag with your lab assignment.

**The above section of the lab needs to be finished by the end of lab session on Jan 26th.**

## 2. Introduction to control strategies in robot navigation

In this section, we will explore different paradigms to control the movements of a robotic platform. In this case, we will focus on the changes in position and orientation of a wheeled robot. For convenience, we will return to the simulation setting.
This means that we will set our environment variables to its previous values of localhost in the .bashrc file. 

### 2.1 Executing robot motions in open-loop control

Open-loop refers to the robot's operation created by the input signal does not depend on the system's output. Specifically, we will create commands for the robot to move forward 1.5 meters.

1. Launch a simulated turtlebot3 in the stage_1 world.
   ```bash
   $ roslaunch turtlebot3_gazebo turtlebot3_stage_1.launch
   ```

2. By knowing the distance to be traveled, we can determine the constant speed and the amount of time that constant speed needs to be held to cover said distance. Use the command-tool rostopic to publish velocity commands to the robot:
   ```bash
   $ rostopic pub -1 /cmd_vel geometry_msgs/Twist '{linear: {x: <value>, y: 0.0, z: 0.0}, angular: {x: 0.0,y: 0.0,z: 0.0}}'
   ```
   After a certain amount of time (pos = vel * time), you will publish a twist message to effectively stop the robot from moving:
   ```bash
   $ rostopic pub -1 /cmd_vel geometry_msgs/Twist '{linear: {x: 0, y: 0.0, z: 0.0}, angular: {x: 0.0,y: 0.0,z: 0.0}}'
   ```
    
   For your convenience, we have prepared a simple python script that submits the commands to the terminal by using the os library. You will need to complete your selected values for time and speed.

**Deliverables:**

1. Report the chosen strategy (published values) to complete the task of moving 1.5m forward in open-loop.
    
2. Inspect the turtlebot3's position in Gazebo. (World -> Models -> turtlebot3_burger -> pose -> x). Did the robot move 1.5m accurately?
    
3. Compare your desired traveled value of 1.5m with the actual position of the robot in gazebo, and the reported value in the /odom topic (use rostopic echo /odom). Discuss differences.
  
4. Mention the challenges of operating the robot in open-loop, particularly when the motions increase in complexity.

5. How would the sequence of commands look if you wanted to complete a patrol pattern (e.g. a triangle) in open-loop? Report the solution in pseudocode, commands should include GoForward(distance),WaitTime(time), Rotate(angle in degrees).

6. Modify the given open loop file to achieve this patrol motion.

7. How close to the start location did your robot finish? Use values from both: odometry and gazebo pose.

### 2.2 Executing robot motions in closed-loop control

In closed-loop operation, the robot's input signal depends on a reference value that we want the output to be, and the comparison against the robot's current output through sensor feedback. We will create commands for the robot to move forward 1.5 meters by using the readings of some of its sensors, namely odometry and laser.

1. Create a node that subscribes to the /odom topic and publishes to the /cmd_vel topic. It will read the initial /odom value and only stop publishing commands to the velocity topic when the current value increases by 1.5m. Use the file close_loop_odom.py as a starting point.
    
2. Create a node that subscribes to the /scan topic and publishes to the /cmd_vel topic. It will read the initial /scan value corresponding to the front of the robot and only stop publishing commands to the velocity topic when the current scan value decreases by 1.5m. Use the file close_loop_laser.py as a starting point.

**Deliverables:**
Run your closed-loop nodes to move the robot 1.5 meters forward and compare the performance of using /odom vs. /scan. Also check the robot's position in Gazebo through the plotting utility and compare to answer following questions:

1. How do each closed-loop control compare to the open-loop performance?
2. Record a video of the robot's performance for each closed-loop control node. Attach your video links.

## 3. Extra credit: Simulated Wall-following behavior

Now that we have completed motion using open and closed-loop control, we will go further into closed-loop by adding a controller step. Instead of using the error between the difference of an output measurement of our system and a specified reference value, the controller will use this error as input and output values to be used directly by the system. In our particular case of the simulated turtlebot3, we will use the readings from the laser sensor and a reference value of 0.5m to keep the robot driving parallel to a wall in the environment. 
We will provide code that you will need to complete, where a controller will use the error in the distance to the wall to output values from a PID controller that will modify the /cmd_vel values

1. Download the wall_follower and PID python files from the course materials and add them to your workspace (e.g. turtlebot3/turtlebot3_example/nodes folder). You will need to use the chmod +x <filename> command to make both files executables.
   ```bash
   $ rosrun turtlebot3_example wall_follower.py
   ```
    
2. Complete the code by selecting the correct topics to subscribe and publish, making sure that the readings from the lidar sensor are used correctly (you are interested in keeping a wall to the right side of the robot at a 0.5 distance at all times, this maps to a specific position in the ranges array).
    
3. Launch a simulated turtlebot3 burger in the empty world in Gazebo. Change the initial position of the turtlebot3.
   ```bash
   $ roslaunch turtlebot3_gazebo turtlebot3_empty_world.launch x_pos:=-19.0 y_pos:=0.0
   ```
    
4. Go to the Insert model tab in Gazebo's left panel and add a "Grey Wall". Go into the Model Editor to modify the geometry of the link in both visual and collisions tab (X = 20.0). Set the pose of the new long grey wall to x=-0.8, y=0.0
    
5. Run (rosrun) the wall_follower node. We will change the values in the main function of the file to modify the PID controller parameters and observe performance. Every time you terminate the launch you need to publish a /cmd_vel message with zeros to stop the turtlebot3. You also need to reset the world poses in Gazebo (Ctrl+Shift+R). This step may have to be done several times before you see the robot in its original pose.

**Deliverables**

1. Run the plotting node (plot_odom.py) to visualize the change of the error value over time with the different PID parameters values and save the plots for each case. You can also use the Gazebo plotting Utility and export the resulting plot.
    
2. Describe what is happening in each of the 6 plots you create. For example: time for error to go to zero, is it oscillating, is there stationary error?
    
![image](https://github.com/user-attachments/assets/87fa7ef1-9843-4783-80d3-e911363d904d)

   [Image: Parameters for PID]
    
   For the custom values of the PID, you should aim to have a response that goes fast to the desired reference, has little or no oscillation in the response and its response is centered on the desired response (no stationary error)
    
3. Compare the performance of the six controllers mentioned in the previous table in terms of:
   a. Time it takes to reach the desired goal (error=0).
   b. Peak oscillation value.
   c. Stationary error (value at which the robot settles and moves forward).
    
4. Describe some of the challenges you faced with this wall following task and the steps you took to overcome them.
    
5. Mention at least 2 applications where PID controllers would be useful to a robotic implementation (e.g. navigation)