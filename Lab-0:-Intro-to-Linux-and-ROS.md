# 1. Computer setup

Welcome to TECHIN 516 Robotics Lab 1! We will be using this Github repo and wiki to work through a series of labs to practice base skills working with robots. The instructions and code in this repo assume you are working on the Ubuntu 22.04 operating system with ROS 2 Humble Hawksbill. To use Ubuntu 22 you have a couple options based on the computer you have: 

| Method | Intel Mac | Arm Mac | Intel Windows | Arm Windows | Lab Laptops |
| - | - | - | - | - | - | 
| Dual-boot | yes | no | yes | no | Ubuntu already installed |
| Virtual Machine | yes | [yes](https://uwnetid.sharepoint.com/:w:/r/sites/gix/Shared%20Documents/Shared%20Externally/Shared%20with%20Student%20IT%20Employees/Course%20Resources/TECHIN%20514%20-%20Hardware%20%26%20Software%20Lab%20-%20Robotics/Installing%20a%20Linux%20VM%20on%20Mac%20M1%20Guide.docx?d=w6db6355a2f2840c39c424867cd2c891a&csf=1&web=1&e=bVffSS) | [yes](https://linux.how2shout.com/how-to-install-ubuntu-22-04-lts-iso-in-virtualbox-vm-to-test-it/) | yes | |

All the code will work most reliably on an operating system that has been installed directly to the machine, either as a stand-alone operating system like the lab laptops or dual-booted on your personal device. 

If you choose to use the lab laptops we suggest storing your work on a personal drive or in the cloud to avoid reliance on specific machines. Sign into the lab laptops with your UW net ID and password.

Virtual machines may not work for everything but it is still beneficial to run your own Linux environment to allow you to experiment with the concepts and code at home. 

Begin by choosing a method and sign into Ubuntu 

# 2. Linux Exercises

Now that you have a working Linux environment, we're going to practice using the terminal to navigate your computer and manipulate files and data. All the details you need should be included in the class slides. Additionally there are countless great resources for learning Linux online. Create a lab report document with your name, date, lab number, and solutions. For each of the Linux questions below, record the command line used to perform each step. Each solution should be **one single** command.

1. Create a directory inside your home directory named `TECHIN516Lab0`.
    
2. Download the file [lab0_linux.zip](https://github.com/user-attachments/files/16619690/lab0_linux.zip) and save it into your new `TECHIN516Lab0` directory. Unzip the file inside the same directory.
    
3. Assume you are in the _lab0_linux_ directory, Copy the file `car_brain.py` from the current directory to the `src` subdirectory.
    
4. List the files in the `lab0` directory, in "long listing format".
    
5. List all files, including hidden files, in the `src` directory, in reverse alphabetical order and long listing format.
    
6. Rename the file `move_car.py` to `MoveCar.py`. Hint: using `mv`.
    
7. Delete the files `tobedelete1.txt` and `tobedelete2.txt`.
    
8. Self Discovery: You can use a * (asterisk) as a "wild-card" character to specify a group of files. For example, `*foo` means all files whose names end with foo, and `foo*` means all files whose names begin with foo. You can use a wildcard in the middle of a file name, such as foo*bar for all files that start with foo and end with bar. List all `.py` and `.txt` files in the current directory. Note that the `ls` command can accept more than one parameter for what files you want it to list.
    
9. Self Discovery: What command can output the contents of a file to the terminal? Please use that command to output the contents of the file `CMakeLists.txt` and redirect the output to a new file called `redirection.txt`. Record the single command.
    
10. How many lines in the file `CMakeLists.txt` containing the word `cpp`?

# 3. ROS 2 Tutorials

We have just switched from ROS 1 to ROS 2, a newer Robot Operating System in 2024 summer. The distribution (version) we are using is Humble Hawksbill (Humble for short). GIX IT has installed ROS 2 on all 8 laptops in the robotics lab. Log in with your own NETID to complete the labs. 


Please finish beginner level core ROS 2 tutorials on the ROS 2 Documentation page: 

* [Beginner: CLI tools](https://docs.ros.org/en/humble/Tutorials/Beginner-CLI-Tools.html)
* [Beginner: Client libraries (Python Required, C++ Recommended)](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries.html)

It is also where you can always look back for resources if you have any questions on ROS 2 libraries and usages. Getting familiar with these ROS 2 concepts will be very useful in your following studies.

## 2.1 Beginner: CLI Tools

Follow the instructions in this section to learn about some basic command line interface (CLI) tools. 

### a. Configuring environment

Sourcing is one of the most important yet forgotten task when completing labs. Learn how to source and when to source. 

Take a screenshot of running: ```printenv | grep -i ROS```. 
   
### b. Using turtlesim, ros2, and rqt

Use the node "turtlesim\_node" and "turtle\_teleop\_key" to draw a path of your first initial and take a screenshot.

### c. Understanding nodes

Take a screenshot of your output of a list of subscribers, publishers, services, and actions.

### d. Understanding topics

Take a screenshot of your rqt graph when teleoping the turtle. 

### e. Understanding services

Figure out how to use the /kill service and use it to remove the second turtle you created in this section. Please write down the command:

### f. Understanding parameters

Take a screenshot of all of /turtlesim node's current parameter values.

### g. Understanding actions

### h. Using rqt_console to view logs

### i. Launching nodes

Take a screenshot of running the multi sim launch file, then answer the question: what does the launch file do? What are the benefits of using launch files/roslaunch?

### j. Recording and playing back data

Record data of all topics for around 10 seconds. After this step, take a screenshot of the info of your recorded bag file ```ros2 bag info <bag_file_name>```:

## 2.2 Beginner: Client libraries

Follow the instructions in this section to learn about some useful client libraries. 

### k. Using `colcon` to build packages

Make sure you follow the tutorials carefully. The created directory and workspace will be used for the entire quarter. Might also be a good idea to back up the directory just in case you want to switch laptop or the workspace corrupted. 

### l. Creating a workspace

### m. Creating a package

### n. Writing a simple publisher and subscriber (Python)

Please briefly explain what does the sample codes do? What are the names of the publisher and subscriber nodes? What's name of the topic? What's the topic type?

When you are done, open a new window, echo the topic that is published/subscribed by the nodes and take a screenshot:

### o. Writing a simple service and client (Python)

What's name of the service? What's the service type?

### p. Creating custom msg and srv files

Take a screenshot of running ```ros2 interface show tutorial_interfaces/srv/AddThreeInts```.

### q. (READ) Implementing custom interfaces 

### r. (READ) Using parameters in a class (Python)

### s. (READ) Using ros2doctor to identify issues