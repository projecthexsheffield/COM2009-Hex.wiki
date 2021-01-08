# Week 2: Odometry-based Navigation

*This session should take you around [2 hours??] to complete.*

## Introduction

TODO...

### Intended Learning Outcomes

By the end of this week's lab session, you will be able to:
1. TODO...

## Getting Started

If you haven't done so already, launch your WSL-ROS environment by running the WSL-ROS shortcut in the Windows Start Menu.  As you will now know, this may take a couple of minutes, but once it's ready this will open up a *terminal application* and an *Ubuntu terminal instance* (which we'll refer to as **TERMINAL 1**)

### Restoring your Environment

Remember that any work that you do within this WSL/Ubuntu environment will not be preserved between sessions and across different University computers.  To restore your work from [the previous lab session](Week-1) then follow these steps:
1. TODO...

### Launching the Robot Simulation

1. In the terminal enter the following command to launch a simulation of a TurtleBot3 Waffle in an empty world:  
        
        [TERMINAL 1] $ roslaunch turtlebot3_gazebo turtlebot3_empty_world.launch
    
> **Remember:** *A `$` symbol indicates a command that can be entered directly into the Linux Terminal.  Enter (or copy and paste) all the text after the `$` into the terminal, excluding the `$`* 
 
A Gazebo simulation window should open and within this you should see a TurtleBot3 Waffle in empty space:

![A Gazebo Simulation of a TurtleBot3 Waffle in an empty world](figures/wk01/gazebo_tb3_emptyworld.png)

## Basic Navigation

You should already know from the [TurtleBot3 Waffle (TODO)]() page that the robot has the following sensors and actuators on-board which allow it to navigate:

* Two independently controlled wheel motors (*differential drive*)
* An Inertial Measurement Unit (IMU) to detect motion & orientation
* A 360&deg; laser displacement sensor (LiDAR) to detect its environment

Two types of *Velocity Command* can be issued to any ROS Robot to make it move:

* **Linear Velocity**: The velocity at which the robot moves *forwards* or *backwards* in one of its axes
* **Angular Velocity**: The velocity at which the robot *rotates* about one of its axes

The TurtleBot3's principal axes are defined as follows:

![](figures/wk02/tb3_axes.png)

Because the TurtleBot3 robot has a *differential drive* configuration, it can only move **linearly** in the **x axis**. In order to move to the left or right, it must first rotate to face the desired direction before moving forward. In addition to this, the robot can only **rotate** about its **z (*yaw*) axis**.

Last week you learnt how to [list all the topics that are currently active on a ROS system](Week-1#rostopic).  Open up a new terminal instance (**TERMINAL 2**) and use what you learnt last week to list all of the topics that are currently active on the ROS system as a result of you launching the Gazebo simulation in the step above.

**Which topic in the list do you think could be used to control the velocity of the robot?  Use the `rostopic info` command on the topic to find out more about it.**

The topic you have identified should use a message of type `geometry_msgs/Twist`. You will have to send messages in this format to this topic in order to make the robot move. In the following cell, use the `rosmsg` command to find out more about the message format (see [here](Week-1#rosmsg) if you need a reminder).

As we learnt above, the TurtleBot3 can only generate **linear velocity** in the **x axis** and **angular velocity** in the **z axis**. As a result, only velocity commands issued to the `linear.x` or `angular.z` sections of this message will have any effect.

#### Exercise 1: Exploring Odometry Data

Another topic that should have appeared in the list of all active topics above is /odom. This topic contains Odometry data, which is also essential for robot navigation and is the basic feedback signal indicating where a robot is located.

In a new terminal window use the rostopic echo command to display the odometry data currently being published by our simulated robot:
$ rostopic echo -c /odom
Expand the terminal window so that you can see the whole topic message.
In another new terminal window launch the keyboard_teleop node as you did last week:
$ roslaunch turtlebot3_teleop turtlebot3_teleop_key.launch
With the rostopic echo terminal and the Gazebo Simulation windows visible, but the turtlebot3_teleop_key terminal window active observe how the odometry data changes as the robot moves around in its simulated world
Once done, press CTRL+C in the first webshell to stop the rostopic echo node (leave the keyboard teleop node running)
Next, with the robot stationary, run a command to read a single message from the /odom topic (you learnt how to do this last week). Find the section of the odometry message that contains the information about the robot's position and orientation. Assign the values that you obtain from this to the variables in the cell below. Highlight the cell (you should see a green border around it) and click the "Run" button or enter CTRL+ENTER to execute the code. The values you entered should be printed below the cell.







   




### Saving your work

Remember, the work you have done in the WSL/Ubuntu session today **will not be preserved** for future sessions and across different University machines automatically!  You need to export your environment to your University U: Drive now, so that you can restore it again for future lab sessions.  To do this... (TODO)

<p align="center">
  <a href="">&#8592; [prev]</a> |
  <a href="Week-2">Week 2: Odometry-based Navigation &#8594;</a>
</p>