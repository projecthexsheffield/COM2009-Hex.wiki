# Week 1: ROS and Linux Basics

## Intended Learning Outcomes

1. 
2. 
3. 

## Introduction

In this first week you will learn about the basics of ROS and some of the key tools and principals of this framework that you will need to know in order to be able to programme robots and work with ROS applications effectively.  For the most part you will interact with ROS using the *Linux command line* and so you will also become familiar with some key Linux command line functions that will help you.  Finally, you will learn how to programme some basic ROS Nodes using Python.

## Packages and Launch Files

ROS applications are organised in *packages*.  ROS packages are collections of scripts, parameters and configurations relating to some common robot functionality, and ROS uses packages as a way to organise all the programs running on a robot.  **The package system is a fundamental concept of ROS, and all ROS programs are organised in this way**. 

1. If you haven't done so already, launch your WSL-ROS environment by running the WSL-ROS shortcut in the Windows Start Menu.  This should open up a *terminal application* and an *Ubuntu terminal instance*.
1. In the terminal enter the following command to launch a simulation of a TurtleBot3 Waffle in an empty world:  
        
        $ roslaunch turtlebot3_gazebo turtlebot3_empty_world.launch
    
    **Note:** *A `$` symbol indicates a command that should be entered directly into a Linux Terminal.  Enter (or copy and paste) all the text after the `$` into the terminal, excluding the `$` itself!*  
1. A Gazebo simulation window should open and within this you should see a TurtleBot3 Waffle (similar to the real robots that you will be working with later this semester) in empty space:
    ![A Gazebo Simulation of a TurtleBot3 Waffle in an empty world](figures/wk01/gazebo_tb3_emptyworld.png)

### Exercise 1: Making the robot move

1. With your Gazebo Simulation up and running, return to the terminal application and open up a new Ubuntu terminal window by pressing the [ADD BUTTON], or pressing the `Ctrl+Shift+T` keyboard shortcut.  In the new terminal instance enter the following command:
        
        $ roslaunch turtlebot3_teleop turtlebot3_teleop_key.launch

1. Follow the instructions provided in the terminal to drive the robot around in its simulated environment
1. When you have finished with this press `Ctrl+C` in the terminal to shutdown the teleop process.

**Summary:** 

You have so far launched two separate ROS applications using the `roslaunch` command.  `roslaunch` is one way to launch ROS programs.  As you should have observed from the above examples, we use this command in the following way:

    roslaunch [package_name] [launch_file]
The command takes two parameters as inputs: `[package_name]` is the name of the *ROS package* containing the functionality that we want to execute and `[launch_file]` is a file within that package that tells ROS exactly what functionality within the package that we want to launch.

### Exercise 2: Exploring a Package

`roscd` is a *ROS command* that allows us to navigate to the directory of any ROS package installed on our system, without us needing to know the path to the package beforehand.

1. Open a new Ubuntu terminal instance and use the `roscd` command to navigate to the `turtlebot3_teleop` package directory on our Linux filesystem:
  
        $ roscd turtlebot3_teleop

1. `pwd` is a *Linux command* which tells us where in our filesystem the current terminal is currently located (i.e. **P**rint **W**orking **D**irectory).  Use this to tell you where exactly the `roscd` command has just taken you to:

        $ pwd
    
    We now know *where* the `turtlebot3_teleop` package is located on our machine, and we can then use further Linux commands to explore this further:
1. `ls` is a Linux command which **lists** the contents of the current working directory.  Use this to list the contents of the `turtlebot3_teleop` package directory.

        $ ls
    
    In the output of this command, items printed in blue will be folders (aka "directories") and items printed in white will be files (files will typically have a file extension too).  *How many items are there in the `turtlebot3_teleop` package directory?  How many of these are folders, and how many are files?*  
    
    *Launch files* for a package are typically located in a *launch* folder within the package directory.  You should have noticed a launch folder in the output from `ls` in the previous step.
1. `cd` is a *Linux command* that allows us to **c**hange to an alternative **d**irectory from within our terminal instance.  Use this to navigate to the `turtlebot3_teleop` package launch folder and then use `ls` again to see what's in there. 
    In this folder you should see the `turtlebot3_teleop_key.launch` file that we executed with the `roslaunch` command in Exercise 1.  We will now have a look at the contents of this file...
1. `cat` is a *Linux command* that we can use to display the contents of a file in the terminal.  Use this to print the contents of the `turtlebot3_teleop_key.launch` file.

        $ cat turtlebot3_teleop_key.launch

**Summary:**

From the output of `cat` i the step above, you should have noticed that the contents of a launch file are contained within a <launch> tag:
    
    <launch>
    ... 
    </launch>
    
Within that, we also have (amongst other things) a <node> tag which tells ROS exactly what scripts or executables to launch, and how to launch them:
    
    <node pkg="turtlebot3_teleop" type="turtlebot3_teleop_key" name="turtlebot3_teleop_keyboard"  output="screen">
    </node>
    
The attributes here have the following meaning:
* __pkg__: The name of the *ROS package* containing the functionality that we want to launch
* __type__: The name of the script (or *Node*) that we want to execute within that package
* __name__: A descriptive name that we want to give to the ROS node
* __output__: The place where any output from the node will be printed (either *screen* where the output will be printed to our terminal window, or *log* where the output will be printed to a log file)

*ROS Nodes* are executable programs that perform specific robot tasks and operations, such as remote (or "teleoperational") control, as we have seen in the above example. 

The `turtlebot3_teleop` package that we have just interrogated here is a package that has been installed on our Linux machine, so the package contents that we have just viewed are fairly minimal, and the Nodes (the source code files) are actually located elsewhere on the system.  In fact, the `turtlebot3_teleop_key` node is actually located in the `/opt/ros/noetic/lib/` directory and **you could use the Linux/ROS command line tools that you have learnt about above to interrogate this file, if you wanted to...**.

When we create packages and nodes of our own these will be located in the package directory as well, and we will learn more about this in the next exercise. 

A ROS Robot may have hundreds of individual nodes running simultaneously to carry out all its necessary operations and actions. Each node runs independently, but uses *ROS communication methods* to communicate and share data with other nodes on the system.

## ROS Communication Methods: Publishers and Subscribers

You can use the *ROS command* `rosnode` to view all the nodes that are currently active on a ROS system.

You should currently have three terminal windows active: the first in which you launched the Gazebo simulation, the second with your turtlebot3_teleop_keyboard node active, and the third where you viewed the contents of the turtlebot3_teleop_key.launch file. Your third terminal should be idle, and so the prompt should look something like this:

user:~/catkin_ws/src/turtlebot3/turtlebot3_teleop/launch$

Use $ cd ~ to go back to your home directory
Use the following command to have a look at what nodes are currently active:

$ rosnode list

You should see the following three nodes listed:

 /gazebo
 /rosout
 /turtlebot3_teleop_keyboard
We can visualise the connections between the active nodes by using the rqt_graph node within the rqt_graph package. We can use rosrun to launch this node directly.

Open the Tools menu and select the Graphical Tools option. Then, in the same terminal window as before, use rosrun to launch the rqt_graph node as follows:

$ rosrun rqt_graph rqt_graph

You should then see something similar to the following in your graphical window (hover over the diagram to enable colour highlighting).

This tool shows us that the /turtlebot3_teleop_keyboard and /gazebo nodes are communicating with one another, where the /turtlebot3_teleop_keyboard node is a Publisher and the /gazebo node is a Subscriber. The two nodes communicate via a ROS Topic, in this case the /cmd_vel topic. We can find out more about this topic by using the rostopic command.

### ROS Topics and Messages








ROS packages are typically organised in the following way, where the essential items are highlighted with [*]:

package_folder/      -- The root folder for the package [*]
  |-launch/          -- A folder for launch files
  |-src/             -- A folder for source files (python scripts etc)
  |-CMakeLists.txt   -- Rules for compiling the package [*]
  `-package.xml      -- Information about the package [*]

Using the cd linux command, navigate to the launch folder within the turtlebot3_teleop package, then use the linux cat command to view the contents of the turtlebot3_teleop_key.launch file:

$ cd launch
$ cat turtlebot3_teleop_key.launch
Copy the contents of the launch file into the cell below: