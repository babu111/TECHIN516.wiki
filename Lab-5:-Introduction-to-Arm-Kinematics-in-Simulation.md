# Introduction to Robotic Arm Kinematics

## Learning Objectives

1. Learn the difference between arm motions in task-space and configuration-space.
    
2. Familiarize yourself with MoveIt! as a ROS component.
    
3. Implement high-level nodes through MoveIt! combined with RViz and Gazebo to move a Kinova Gen3lite arm and a Fetch robotics arm using forward and inverse kinematics.

## 1. Introducing Kinova Gen3lite

### 1.1 ROS Kortex Package Installation

ROS Kortex is the official ROS package to interact with Kortex and its related products. These are the instructions to run in a terminal to clone the ros_kortex repository and install the necessary ROS dependencies.

**Note**: The default branch for git clone is developed for ROS Noetic. If you are using other ROS distributions, please git clone to corresponding branch.

```bash
$ sudo apt install python3 python3-pip
$ sudo python3 -m pip install conan
$ conan config set general.revisions_enabled=1
$ conan profile new default --detect > /dev/null
$ conan profile update settings.compiler.libcxx=libstdc++11 default
$ cd catkin_ws/src
$ git clone https://github.com/Kinovarobotics/ros_kortex.git
$ cd ../
$ rosdep install --from-paths src --ignore-src -y
```

Then, to build and source the workspace:

```bash
$ catkin_make
$ source devel/setup.bash
```

### 1.2 Spawning a Kinova Gen3lite robot in Gazebo

We will use the ros_kortex repository to work with the Kinova arm. In this metapackage, we will use the kortex_gazebo portion for simulation. Execute the following launch file that will bring up a gen3lite in Gazebo and open an RViZ window

```bash
$ roslaunch kortex_gazebo spawn_kortex_robot.launch arm:=gen3_lite z0:=0.8
```

![image](https://github.com/user-attachments/assets/a4acd7df-b8b4-432a-93b3-93e63a214602)


[Image: Spawning in Gazebo]

Note: Once the RViZ and Gazebo windows have been opened, and the terminal shows two green messages ( "You can start planning now!" and "The Kortex driver has been initialized correctly!" ) you can add a Robot model and add a MotionPlanning component in Rviz.

![image](https://github.com/user-attachments/assets/8b5a271a-92ef-4a44-bc35-057be1446402)

[Image: Kinova arm in Rviz]

### 1.3 Using the Interactive Markers to change the robot's pose based on the task-space

You can use the different arrows and rings on the interactive marker, to change positions and orientations of the robot's end-effector. As you use them, you will see an orange version of the robot arm with the proposed new position. Once you have reached a desired position, use the buttons "Plan" and "Execute"(in the MotionPlanning Panel) to make the robot in Gazebo move to the new proposed position. Some useful tools for you to track the robot's motions are:

1. Check the values of the joints:
   ```bash
   $ rostopic echo -n 1 /my_gen3_lite/joint_states
   ```

2. Outputs the pose of the robot's end-effector with respect to the world (in this case Gazebo's origin):
   ```bash
   $ rosrun tf tf_echo /world /end_effector_link
   ```

3. You may also consider using the base link as the reference:
   ```bash
   $ rosrun tf tf_echo /base_link <END-EFFECTOR LINK>
   ```

If you want to change the state of the gripper, you need to change the Planning Group (in the MotionPlanning Panel) from arm to gripper, and you can select a new position.

**Deliverables:**

1. Add a TF component in RViz and enable only the base_link and the end_effector_link. Disable the Motion Planning component to temporarily remove the interactive markers. Add a screenshot of the RViZ view.
    
2. Use rqt_tf_tree to determine the kinematic chain between the two reference frames (base_link and end_effector_link).
    
3. Turn on the Motion Planning component again. The "Goal State" in the MotionPlanning panel allows you to set goals to some predefined positions. Inspect it and report what are the reported robot's joints values and pose (wrt the world) when you send the gen3lite to the following preset positions:
   a. Home
   b. Retract
   c. Select a robot pose that you would choose if you had to pick something from the table. Add a screenshot of the resulting pose of the arm in **Gazebo**.

### 1.4 Using the Joints tab in MotionPlanning to change the robot's pose on the configuration-space

In the MotionPlanning panel, find the "Joints" tab. You will be able to change the values of the different joint angles. Explore the configuration space, determine which joints move in which direction when a positive or a negative angle is given to each joint.

**Deliverables:**

1. Configure the joint angles and move to your desired position. Add a screenshot of the rviz window(including joint values and the robot visualization), use the same tools described in the previous subsection to explore the values for the pose and the joint angles.
    
2. Explain the differences you observed when controlling the robot's position using either the interactive markers or the joint angles.
    
3. Can you change all joint angles from the RViZ window? If not, explain what degree of freedom is not available and how that impacts the poses you can reach with the robot.

