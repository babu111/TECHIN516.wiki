Here's the GitHub wiki format version of the LaTeX document you provided:

# Safe wandering using path planning algorithms

## Learning Objectives

1. Review and modify code to execute different path planning algorithms on a simulated turtlebot3.
    
2. Compare and contrast the performance of different algorithms (Djisktra and A*) as global planners in the ROS navigation stack.
    
3. Explore challenges and limitations of different planning algorithms to learn the trade-offs of choosing one over another.

## 1. Install and test the global_planner package

This global_planner package is one of the packages from the ros navigation stack meta-package. It provides a wrapper on the navigation class that allows to select the type of planning algorithm used for the global plan, using the information from a map. For this lab, we will assume the map has already been created and saved (.pgm and .yaml files). If you wish to try the global planner on a new environment, you can either launch the gmapping demo and save the new map, or add a gmapping node for SLAM in your launch file. Information about the 
[navigation stack](http://wiki.ros.org/nav_core) and the [global planner](http://wiki.ros.org/global_planner) can be found in the ROS wiki.

1. Download the zip file with the global_planner package from the course materials on canvas.

2. Extract the zip file and place the global_planner folder in your src folder in your workspace (~/catkin/src/). You will need to build your package from the /catkin_ws/ directory. Make sure that all dependencies are installed before building the package:

   ```bash
   $ rosdep install --from-paths src --ignore-src -r -y
   ```
    
   ```bash
   $ catkin_make global_planner
   ```
    
3. Once the build has successfully finished, source your new workspace (source devel/setup.bash), launch a turtlebot3 gazebo instance and run the test_planner launch file:
    
   ```bash
   $ roslaunch turtlebot3_gazebo turtlebot3_world.launch
   ```
    
   ```bash
   $ roslaunch global_planner test_planner.launch
   ```
    
   You should be able to see the following topics as active after rostopic list:
   - /move_base/GlobalPlanner/plan
   - /move_base/GlobalPlanner/potential

4. Once you find these topics in your list, your package is successfully installed. If you find any trouble with this, contact the instructors or TA.

## 2. Path planning algorithms

### 2.1 Adding the global planner to the turtlebot3 navigation stack.

In previous labs, turtlebot3_navigation.launch is launched before we used the 2D Nav Goal. If you look into the launch file, you will notice it launches move_base.launch -- it is where to configure the planners in turtlebot's navigation stack. We want to create a new navigation stack by duplicating the launch files and modifying the copied files as needed.

1. Make copies of launch files in the turtlebot3_navigation package:
   a. move_base.launch → move_base_path_planning.launch: the changes made to this new file are related with adding the global_planner. Details will be provided later.
   b. turtlebot3_navigation.launch → turtlebot3_path_planning.launch: the main difference in this new file is launching the move_base_path_planning.launch file created in step a.
      
      You need to make the change in the "turtlebot3_path_planning.launch" file on the move_base node to include the new move_base_path_planning.launch file

2. Download the parameters .yaml file (global_planner_params_burger.yaml) and place it in the turtlebot3_navigation/param folder. This file allows you to make changes to the global planner parameters. Refer to the [ROS wiki](http://wiki.ros.org/global_planner) for details on what each parameter does.
    
3. In the move_base_path_planning.launch file, add a global planner as a parameter of the move_base node in the launch file:
   a. `<param name="base_global_planner" value="global_planner/GlobalPlanner" />`
   b. `<rosparam file="$(find turtlebot3_navigation)/param/global_planner_params_burger.yaml" command="load"/>`

![image](https://github.com/user-attachments/assets/485d9feb-9c22-4790-808c-29d7a4156d45)

   [Image: Global Planner yaml file]

### 2.2 Run the new navigation stack.

1. Launch a gazebo instance of the burger in the turtleworld3_world:
    
   ```bash
   $ roslaunch turtlebot3_gazebo turtlebot3_world.launch
   ```
    
2. Launch the new turtlebot3_path_planning.launch. Before sending any Navigation goals, remember to provide a 2DEstimate for the actual position of the robot in RViz. For this lab, we will disable the Global and Local costmaps that come as default in the RViZ configuration for navigation.

   ```bash
   $ roslaunch turtlebot3_navigation turtlebot3_path_planning.launch
   ```

   **Tip**: The 2DEstimate point with the RViz GUI provides the robot's initial position and orientation; a large mismatch between the robot's estimates and its actual position may result in a fatal error for the launched file.

3. Customize the RViz visualization components
   a. Turn off the Global Map and Local Map, and add by topic the GlobalPlanner/potential topic as another map. Choose costmap to be the color scheme.
   b. Change the topic of Planner Plan to GlobalPlanner/plan.
    
4. Publish four sequential points for the robot to navigate towards(P₀ → P₁→ P₂ → P₃ → P₀). You may publish in the /move_base/goal topic through a node (path_planning_goal.py from Canvas), or you may use rostopic pub from the command line. You will need to pay attention to the contents of the message as the pose is given by a position vector and an orientation using quaternions.

   **Notice**: The visualization of the potential map doesn't look like what the figure shows.
    
   ![image](https://github.com/user-attachments/assets/cbe9f231-349e-4a8d-8c16-2de4f0b24b4a)

   [Image: Four sequential points]

5. This sequence you will attempt using two global planners: Djikstra and A* (you will need to change the parameters accordingly and report your best performing combination)
   a. As it will come to your attention, when using dijkstra the planner works best if you use gradient descent and not a grid; the opposite is true for A*. Also the value for neutral_cost is relevant (lower for Dijkstra, medium for A*). The option of use_quadratic may or may not help. The cost_factor might influence how much the local planner will be used.
        
   b. Some parameters can be changed dynamically using the command:
        
      ```bash
      $ rosrun rqt_reconfigure rqt_reconfigure
      ```

**Deliverables:**

1. For both global planners, you will also gather the following quantitative information (highly recommend to create a table):
    
   a. For each chunk of the path (P₀ → P₁, P₁ → P₂, P₂ → P₃, P₃ → P₀), report the travel time (rough estimation is ok.)
      
   b. Describe qualitatively whose path length was shorter for A* and Djikstra. 

   c. What did you observe from the potential map?
       
   d. Discuss the advantages and disadvantages of the two path planning algorithm.
       
2. Use your pillar model (created in Lab1), and add it as an obstacle in the turtlebot3_world. Turn on the Local Map visualization in Rviz. Attempt to send a 2DNavigationGoal where the robot has to circumvent the new obstacle.
   a. Report your choice for obstacle location by taking a screenshot, and your robot's initial position as well as the selected goal position and orientation. (Tip: you may want to use the topic /move_base/goal, and echo it, to obtain position and orientation vectors)
        
   b. Describe the actions of the robot: 
      i. Does the robot reach its intended goal in A* and Djikstra?
      ii. What did you observe from the global planner and local planner?

## 3. Path planning with the physical robot

This portion of the lab assignment will entail repeating the same process for testing the two global planners, now using the GIX map. You have already completed a map for this environment. If you do not have the .pgm and .yaml files associated with the GIX map you will have to run the gmapping demo and teleoperate the robot around the map before getting started.

We will have to repeat the connection instructions for the physical robot. Changes to be made in the environment variables and the ~/.bashrc file.
    
Instead of providing a sequence of 4 points as navigation goals, the physical implementation will include only 2 points, with two paths: One from P₀ → P₁, and another P₁ → P₀. P₀ will be your starting position (marked with a black X), P₁ will be marked by a blue X.
    
**Deliverables:**

1. Using the global_planner with both algorithms (Dijkstra and A*) to report:
   a. the travel time (rough estimation is ok.)
            
   b. If any collisions occur, note them and comment on possible causes of the collisions.
  
2. Reset the robot to the initial position P₀, and then add an obstacle in the map environment. Attempt the navigation to P₁ and comment on the execution using both planners:
   a. Does the robot reach its intended goal in A* and Djikstra?
   b. What did you observe from the global planner and local planner?