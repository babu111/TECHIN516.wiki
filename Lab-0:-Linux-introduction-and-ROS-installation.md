# Linux Exercise

All the details of Linux you need are in the slides. Now we will use Linux for practice. Type the command you use for each problem. Each solution should be **one single** command. 

1. Create a directory inside your home directory named Tech516Lab0.

   **Solution:**

2. Download the file
[lab0_linux.zip](https://github.com/user-attachments/files/16619690/lab0_linux.zip)
 and save it into your new Tech516Lab0 directory.

   Unzip the '.zip file':
   ```bash
   unzip lab0_linux.zip
   ```

3. Assume you are in the *lab0_linux* directory, Copy the file *car_brain.py* from the current directory to the *src* subdirectory.

   **Solution:**

4. List the files in the *lab0* directory, in "long listing format".

   **Solution:**

5. List all files, including hidden files, in the *src* directory, in reverse alphabetical order and long listing format.

   **Solution:**

6. Rename the file move_car.py to MoveCar.py
   hint: using mv.

   **Solution:**

7. Delete the files *tobedelete1.txt* and *tobedelete2.txt*

   **Solution:**

8. Self Discovery: You can use a * (asterisk) as a "wild-card" character to specify a group of files. For example, *foo means all files whose names end with foo, and foo* means all files whose names begin with foo. You can use a wildcard in the middle of a file name, such as foo*bar for all files that start with foo and end with bar.

   List all ".py" and ".txt" files in the current directory. Note that the ls command can accept more than one parameter for what files you want it to list.  

   **Solution:**

9. Self Discovery: What command can output the contents of a file to the terminal? Please use that command to  output the contents of the file *CMakeLists.txt* and redirect the output to a new file called *redirection.txt* Write the single command below.

   **Solution:**

10. How many lines in the file *CMakeLists.txt* containing the word "cpp". Write the single command below.

    **Solution:**

# ROS 2 Tutorials

We have just switched from ROS 1 to ROS 2, a newer Robot Operating System in 2024 summer. The distribution (version) we are using is Humble Hawksbill (Humble for short). GIX IT has installed ROS 2 on all 8 laptops in the robotics lab. Log in with your own NETID to complete the labs. 


Please finish beginner level core ROS 2 tutorials on the ROS 2 Documentation page: 

* [Beginner: CLI tools](https://docs.ros.org/en/humble/Tutorials/Beginner-CLI-Tools.html)
* [Beginner: Client libraries (Python Required, C++ Recommended)](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries.html)

It is also where you can always look back for resources if you have any questions on ROS 2 libraries and usages. Getting familiar with these ROS 2 concepts will be very useful in your following studies.

## 2.1 Installing and Configuring Your ROS Environment

Please follow the instructions in tutorial 1 to set up your ROS environment and create a ROS workspace for catkin. Please take a screenshot for "echo $ROS_PACKAGE_PATH".
**Your screenshot is shown below**:

## 2.2 Navigating the ROS Filesystem

After soucing the setup.bash in your workspacex, please take a screen-shot of you using **rospack**, **roscd** and **rosls** and their results.Your screenshot is shown below: 

## 2.3 Creating and Building a ROS package

Following tutorial 3 and 4, please provide a screenshot of the list of files in the src folder in the catkin workspace:

## 2.4 Understanding ROS Nodes

Please answer the following questions:

1. How to run the ROS master. FOR ROS 2: DISCOVERY SERVER

   **Solution:**

2. How to run the turtlesim_node.

   **Solution:**

3. How to check the list of running ROS nodes.

   **Solution:**

## 2.5 Understanding ROS Topics

1. Use the node "turtlesim_node" and "turtle_teleop_key" to draw a path of your choice and take a screenshot. Your screenshot is shown below:

2. Please briefly explain what is ROS topic, what is ROS message, their relationship and how to check the type of topic.

## 2.6 Understanding ROS Services and Parameters

1. Use the spawn service in turtlesim_node to create a new turtle at **(x,y) = 2, 3; theta = 0.5; name = "turtleNo2"** and take a screenshot of TurtleSim window:

2. Figure out how to use the /kill service and use it to remove the turtle you created in the question 1. Please write down the command:

## 2.7 Using roslaunch

There is an example launch file in the Lab0.zip. Check the content and roslaunch it. Please explain what does the launch file do? What are the benefits of using launch files/roslaunch?

**Answer:**

## 2.8 Creating a ROS msg and srv

As we have learned ROS messages and ROS services, here we will learn how to write customized messages and services. 

1. Please follow the tutorial to create a msg file named Num in the beginner_tutorials package. Modify the package.xml and CMakeLists.txt, and provide a screenshot of the result of 
   ```bash
   rosmsg show Num
   ```

2. Follow the tutorial to create a srv named AddTwoInts in beginner_tutorials. Then provide a screenshot of the result of 
   ```bash
   rossrv show beginner_tutorials/AddTwoInts
   ```

## 2.9 Writing a Simple Publisher and Subscriber (Python)

Please briefly explain what does the sample codes do? What are the names of the publisher and subscriber nodes? What's name of the topic? What's the topic type?

**Answer:**

## 2.10 Examining the Simple Publisher and Subscriber

After running the two nodes, let's do one more step. Open a new window, echo the topic that is published/subscribed by the nodes and take a screenshot:

## 2.11 Writing a Simple Service and Client (Python)

What's name of the service? What's the service type?

**Answer:**

## 2.12 Examining the Simple Service and Client

After finishing the tutorial, you will have an idea about how the server and client works. When you write your own service, you may want to examine that your service runs properly before writing the client. As the add_two_ints_server is running, try to examine that service runs as expected using 2 plus 3 as a test case and take a screenshot. (Hint: use rosservice)

## 2.13 Recording and playing back data

Follow the tutorial 17, record data of all topics for around 10 seconds. After this step, please take a screenshot of the info of your recorded bag file: