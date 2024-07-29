# Arm Kinematics in the Physical Robot

## Learning Objectives

1. Learn the difference between arm motions in task-space and configuration-space
    
2. Familiarize yourself with both forward and inverse kinematics in a robotic arm with 6 revolute joints.
    
3. Familiarize yourself with MoveIt! as a ROS component with a physical Kinova Arm gen3_lite.

## 1. Introducing the Kinova robotic arm as a physical platform

### 1.1 Connecting to the physical Kinova robotic arm

We have used the Kinova robotic arm in simulation in the previous lab. Today we will have the opportunity to familiarize ourselves with the actual physical robot. 

![image](https://github.com/user-attachments/assets/d683fa09-0b8c-4b49-911d-2f3b5e60a609)

[Image: physical kinova arm]

**Instructions:**

1. Open your browser and type your assigned robot's IP address. This will open the Kinova Web App. The username is and the password are both "admin". 

![image](https://github.com/user-attachments/assets/fbb06a2f-8c9d-4664-8819-c141536df8a9)

[Image: kinova web app]
    
2. In the Systems -> Monitoring you will see the current status of the robot's joints: joint angle values, pose of the end effector with respect to the base, velocities and efforts for each joint.

3. In the bottom panel there are two buttons: Pose and Angular. Each one of these, changes the position of the robot arm in a different working space: "Pose" changes the position and orientation of the end effector (task space), while "Angular" changes each joint angle value (configuration space).

![image](https://github.com/user-attachments/assets/43d62ccd-0260-4c50-a7f8-5644dd1d057c)

   [Image: kinova web app - work space]
   
![image](https://github.com/user-attachments/assets/43dfc706-d5cc-4cb9-8e47-e4a5680a1f77)

   [Image: kinova web app - configuration space (joint space)]

**Note**: Please be mindful as you use the UI's joysticks and keep speeds low and movements small, particularly when movements lead towards the table. Please pay close attention to the robot motion and stop the motion using emergency stop if necessary.

**Deliverables:**

1. Use the Pose tab on the bottom panel to move the robot's end effector towards the Grid quadrant x = 4, y = 6. Select a z pose value greater than 15cm. Close the gripper to 10%. You will have two camera views (one "over-the-shoulder" one "top"). Answering the following three questions:
   a. Report the pose of the end effector (Position and Orientation with respect to the base).
   b. What is the corresponding set of joint angles that match this pose? You can take a screenshot.
   c. The grid on the table is 5cm x 5cm per square. Determine the transformation between the end-effector's reference frame and the grid.
    
2. Take a photo of your robot reaching the required pose.
    
3. Switch to "Angular" on the bottom panel to move the robot to the following joint angle sets of values and report the robot's pose of the end effector from either the Pose tab or from the Monitoring overview by taking a screenshot. Also provide your best estimate of the location from the Grid quadrant.
   a. (17, 340, 134, 270, 338, 290) Gripper at 90%
   b. (357, 21, 150, 272, 320, 273) Gripper at 30%

### 1.2 Spawning a Kinova robot arm using Kortex Driver

We will use the ros_kortex repository to work with the Kinova arm. In this metapackage, we will use the kortex_driver portion. Execute the following launch file that will bring up the gen3_lite controllers, MoveIt! Configurations and an RViZ window.

```bash
~$ roslaunch kortex_driver kortex_driver.launch arm:=gen3_lite ip_address:=<IP OF ROBOT>
```

**Note:** Once the RViZ window has been opened, and the terminal should show two green messages ( "You can start planning now!" and "The Kortex driver has been initialized correctly!" ). At this point, you can add a MotionPlanning component in RviZ.

![image](https://github.com/user-attachments/assets/39b9639a-8126-494c-88e6-7717ae836095)

[Image: kinova Rviz]

### 1.3 Using the Interactive Markers to change the robot's pose based on the cartesian-space

**Instructions:**

1. You can use the different arrows and rings in the RViZ interactive marker, to change position and orientation of the robot's end-effector. As you use them, you will see an orange version of the robot arm with the proposed new position. Once you have reached a desired position, use the buttons "Plan" and "Execute" to make the robot in Gazebo match the new proposed position. Some useful tools for you to track the robot's motions are:

   ```bash
   ~$ rostopic echo -n 1 /my_gen3_lite/joint_states
   ```
   which publishes the values of the joints.
    
   ```bash
   ~$ rosrun tf tf_echo /base_link <END-EFFECTOR LINK>
   ```
    
   which outputs the pose of the robot's end-effector with respect to the base of the robot. You may also come to realize that there are other links on the robot's gripper that might report different values. You can use the following command to generate a PDF with the TF tree for the robot:

   ```bash
   ~$ rosrun tf view_frames
   ```
    
2. If you want to change the state of the gripper, you need to change the Planning Group from arm to gripper, and you can select a new position.

**Deliverables:**

1. What are the reported robot's joints values and end-effector pose (position and orientation w.r.t. the base, consider using both end_effector_link and tool_frame links) when you send the arm to the following positions:
   a. Home
   b. Vertical
   c. Grid quadrant x = 4, y = 6. Note: Keep the z-pose value greater than 15cm to avoid hitting the ground.
    
2. Compare the results reported by the Kinova Web App Monitoring against the reported values from tf_echo and joint_states for the 3 previous positions. Discuss any potential source for difference in the two sources. You can take screenshots to compare. 

### 1.4 Using the Joints tab in MotionPlanning to change the robot's pose on the configuration-space

**Instructions:**

In the Motion Planning component, find the Joints tab. You will be able to change the values of the different joint angles. Explore the configuration space, determine which joints move in which direction when a positive or a negative angle is given to each joint.

**Deliverables:**

1. Use the same tools (tf_echo, joint_states, and the reported values in the Kinova Web App) described in the previous subsections to explore the values for the pose and the joint angles of the following sets:
   a. (17, 340, 134, 270, 338, 290) Gripper at 90%
   b. (357, 21, 150, 272, 320, 273) Gripper at 30%
    
2. Describe any differences between using the Joints tab in RViZ and the Angular tab in the Kinova Web App. For example, What are the benefits or challenges of using one over the other?

### 1.5 Pick up the cube

You can choose any methods you learned to finish the deliverables in this section.

**Deliverables:**

1. Take a video of the robot arm attempting to picking something(ideally a cube) up from your table. Aim the x-y location based on your Quadrant grid location x = 8, y = 3, z = (above the table constraint).(If x= 8, y = 3 is too far to get, then you can pick the point of your choice but you need to report which point you pick.) You can use your previously found transformation between the grid and the robot's axes.
    
2. Select (and report) a percentage for the relative position of the gripper. Additionally, report the end_effector's pose. 

## 2. Introducing Planning Scene Objects in MoveIt! (Only simulation)

**Instructions:**

We will go through the steps of adding an object to our planning scene, which in turn will serve as a constraint when MotionPlanning is creating safe motions for the robot to reach different positions. Using the RViZ tab called Scene Objects, select a "Box" with dimensions 1m for all three axes (x, y, z).

Change the position values to the ones on the picture below (x= 0.55, y = ±0.45, z = -0.48) to set the scene object a little above the table level in the physical world. 
Tick the box next to Box_0 name (you may rename it), to attach the object to the base_link.

![image](https://github.com/user-attachments/assets/370cbaf7-1fdc-41ed-b5fd-5971013efc8f)

[Image: kinova Rviz]

Finally, publish the changes made so the move_group instance saves the changes to include in planning stages.

**Deliverables:**

Use the interactive markers to move the gripper towards the planned scene object. 
1. Describe what you see in terms of pieces of the robot changing colors.
2. Hit the plan button (not execute) and report on any changes in the terminal or the status in the Planning tab.

## 3. Pick and Place task

Now that we have familiarized ourselves with the Kinova arm both in simulation and in the real world, we will expand our knowledge towards a common robotic arm task: pick and place.

**Instructions:**
For this portion of the assignment, we will return to the simulated Kinova Arm.

```bash
~$ roslaunch kortex_gazebo spawn_kortex_robot.launch arm:=gen3_lite
```

In Gazebo, on the left panel's "Insert" tab, find the "Wooden cube 7.5cm" object and add it to the world on a position on the ground within the robot arm's workspace (space that can be reached by the arm).
Add another planned scene object, to avoid hitting the ground with the robot's end effector. You can follow the same instructions from RViZ.
The pick and place task can be summarized in the following steps:

1. Reach position above the center of the object to be picked with gripper oriented
2. Adjust gripper to open or semi-open state.
3. Decrease the end-effector's z-value position
4. Close gripper to grasp object.
5. Reach position above the desired location to place the object with gripper oriented.
6. Decrease the end-effector's z-value position
7. Open gripper to release object.
8. Increase the end-effector's z-value position to clear the object
9. Return to home position.

The goal of this section is to get familiar with this pick and place sequence and complete it step by step. To avoid errors during the executions, you are suggested to configure the program by running

```bash
$ rosrun rqt_reconfigure rqt_reconfigure
```

Set allowed_execution_duration_scaling to be 4 and uncheck the execution_duration_monitoring.

![image](https://github.com/user-attachments/assets/0f6d0c3d-afe8-48c5-bb3f-2c48f8f40d3f)

[Image: Configuration]

**Deliverables:**

1. Attempt the pick and place steps through RViZ. Report values of interest used to complete the task:
   a. Pose of the cube and desired placing location.
   b. Selected height to approach object.
   c. Percentage of the gripper's open/close position.

2. Record a video of the completed task.

3. Discuss some of the challenges you faced to complete the task