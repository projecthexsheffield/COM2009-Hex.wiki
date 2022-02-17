# Working with the *Real* TurtleBot3 Waffles

## Introduction

So far in this Wiki you have worked in simulation only. The material in *this section* however is here to help you apply your simulation-based ROS knowledge to our *Real TurtleBot3 Waffle Robots!* We start off on this page with the fundamentals: how to get started with the robots and our dedicated *Robot Laptops*, and how to get ROS up and running between the two. After that, the following pages take you through some exercises that you can have a go at to get more familiar with the hardware, to support the real-robot based assignments that you will need to complete for your course. 

### Handling the Robots

You'll be very familiar with the simulated version of our TurtleBot3 Waffle robots by now, but the real ones are even better! You may recall [the overview of the robots from the Home Page](Home#tb3), but here is the figure again, to remind you what the real ones look like:

<p align="center">
  <img width=600 src="figures/home/tuos_waffle.png">
</p>

As you can see, the robots have lots of exposed sensors and electronics and so you must take great care when handling them to avoid the robots becoming damaged in any way.  When handling a robot, always hold it by either the black waffle layers, or the vertical support pillars.

> *Do not pick the robot up or carry it by the camera or LiDAR sensor! These are delicate devices that could be easily damaged!*

A lot of the electronics are housed on the middle waffle layer. Try not to touch any of the circuit boards, and take care not to pull on any of the cabling or try to remove or rehouse any of the connections. If you have any concerns with any of the electronics or cabling, if something has come loose, or if your robot doesn't seem to be working properly then ask a member of the teaching team to have a look for you.

The robots will be provided to you with a battery already installed and ready to go. Don't try to disconnect or remove the battery yourselves! The robot will beep when the battery is low, and if this happens ask a member of the team to get you a replacement (we have plenty).

<!-- ### Health and Safety

TODO -->

## Local vs. Remote Deployment

There are two options when working with the real robots:

1. **"Local" Deployment**: The robot has an Up Squared Single Board Computer on-board, which runs Linux and ROS. One option we have, then, is to create ROS packages and nodes directly on the robot's filesystem and execute them on the robot itself, i.e. executing them *'locally'*.  
1. **"Remote" Deployment**: ROS is network-based and can work over a WiFi connection, so we can very easily add additional *external* devices into our ROS network (e.g. a laptop computer), create ROS packages and Nodes, and execute these on the external device to invoke changes to a robot connected to the same ROS network.

For the most part, these pages assume that you will be deploying your ROS nodes *remotely*, and we have a fleet of pre-configured *Robot Laptops* in the lab that are set up to allow you to do this. In some cases, you might opt to deploy nodes locally instead, and we have put together [some additional pointers on how to do this here](Real-Robot-Tips#creating-and-executing-ros-nodes-on-the-robot-directly).

In all cases, it is important to remember that ***the ROS Master runs on the robot*** and we will discuss how to launch this shortly... 

## Working with the *Robot Laptops*

The WSL-ROS environment that you used throughout Weeks 1-6 of this Wiki ran **Ubuntu 20.04** and **ROS Noetic**, and the laptops (and robots) that we have in the robotics lab run exactly the same OS/Software. 

On the laptops there is a "student" user account that you should use when working in the lab. The laptop should log you into this user account automatically on startup, but we will provide you with the account password as well, during the lab sessions, should you need it.

Next, there are **three important things** you need to do...

<a name="waffle_mode" />

### Thing 1: Enabling *'Waffle Mode'*

Our robot laptops are also setup to work with [our friendly MiRo robots](https://www.miro-e.com/robot), and so there are two different modes that the laptops can operate in: *'MiRo Mode'* and *'Waffle Mode'*. Clearly, we will want to use the latter, so make sure the laptop is indeed in Waffle Mode by opening up an Ubuntu Terminal Instance on the laptop (using the `Ctrl+Alt+T` keyboard shortcut) and running the follow command:

    $ robot_switch tb3

The following message indicates that the laptop has successfully been switched into *Waffle Mode* (if it wasn't already):

<p align="center">
  <img width=600 src="figures/rr/waffle_mode.png">
</p>

<a name="robot_mode" />

### Thing 2: Enabling *'Real Robot Mode'*

The robot laptops can also be used to work in simulation too (but you've probably had enough of that by now, haven't you?!). To work with the physical robots, make sure that you are in *'Real Robot Mode'* by running the following command:

    $ robot_mode robot

... which should present you with the following message:

    Switching into 'Real Robot Mode' (run 'robot_mode sim' to work in simulation instead).

<a name="pairing" />

### Thing 3: Pairing the Laptop with a Robot

Shortly, we will launch ROS on the robot. This establishes the *ROS Master* on the robot itself, and the laptop therefore needs to know where to look to connect to the same ROS Network. Identify the number of the robot that you are working with by looking at the label printed on its body, which will be of the form:

    dia-waffleX

... where `X` indicates the *'Robot Number'* (a number between 1 and 50). To tell the laptop that this is the robot that you will be working with, run the following command:

    $ pair_with_waffle X

... replacing `X` with the actual number of the robot, as determined above.

You should then see the following message:

    Pairing with robot: dia-waffleX...
    Done. Re-source the .bashrc (by typing 'src') for the changes to take effect.

Do as instructed and re-source your environment now:

    $ src

Once you've done all three of these things, it's a good idea to **close down the terminal window.** Don’t worry if you see a pop-up message saying that "there is a process still running," just click the "Close Terminal" button to proceed. Every new terminal window you open from now on should have the correct settings applied, so you're good to go!

### WiFi

<!-- <a name="ntp" />

**Step 1:**

Connect the laptop to the *eduroam* WiFi network by clicking on the WiFi symbol in the top right-hand corner of the laptop screen and selecting *eduroam* from the list of available networks. Credentials have already been set up, so the laptop should connect straight away. Speak to a member of the teaching team if this doesn't happen.

Once connected, open up a new Terminal Instance on the laptop (using the `Ctrl+Alt+T` keyboard shortcut again). We will refer to this as **[TERMINAL 1]**. In this terminal, run the following command:

    [TERMINAL 1] $ sudo ntpdate ntp.ubuntu.com

...and enter the password for the laptop, when prompted.

We'll need to do this on the robot in a minute too and this makes sure that the time on both of the systems is synchronised, which will ensure that some of the ROS tools that we will use later can work properly. -->

<a name="dialab" />

<!-- **Step 2:** -->

The Robots and Laptops will communicate with one another (via a *ROS Network*) on a special wireless network running in the Diamond called *'DIA-LAB'*. Laptops must be connected to the DIA-LAB network in order for you to communicate with the robots, so **make sure that this is the case now**.  DIA-LAB is an internal network, so you will not be able to access the internet and you should use the Computer Room 3 workstations to access any external resources (such as this Wiki) instead.

Credentials for DIA-LAB should have already been set on the laptops, allowing you to connect straight away, but speak to a member of the teaching team if you are having any issues.

If you do want to connect the laptop to the internet temporarily, then you can also connect it to *'eduroam'*, but be aware that this will break any ROS network that may be running between the laptop and a robot. Credentials for eduroam have already been setup too, so you should be able to connect the laptop to it straight away, but - once again - speak to the teaching team if you are having any issues.

### Available IDE

*Visual Studio Code* is installed on the laptops for you to use when writing/editing your Python ROS nodes. Launch VS Code from any terminal by simply typing `code`, or you could also launch it by clicking the icon in the favourites bar on the left-hand-side of the screen:

<p align="center" >
  <img src="figures/rr/vscode_icon.png" >
</p>

<a name="robot_bringup" />

## Launching ROS on the Robot

There are a number of initial steps that need to be carried out in order to start up your robot and get ROS running.

>**Note:** *As you will have experienced whilst working with ROS in simulation over the last six weeks: you will often need to have several terminal windows running simultaneously. Only close down terminals or shutdown processes (using `Ctrl+C`) when instructed to do so otherwise your robot may not function correctly!*

We will be accessing the robot over the DIA-LAB WiFi network via a *secure shell connection* from the laptop, giving us a Linux terminal running on the robot's single board computer (the [UP Squared board](Home#tb3)). We do this using `ssh`.

***Remember to make sure the laptop is connected to the DIA-LAB WiFi network!***

1. Open up a terminal instance on the laptop, which we will refer to as **TERMINAL 1**. Then, enter the following to establish a connection to your robot via `ssh`:

        [TERMINAL 1] $ ssh robot@dia-waffleX

    ... replacing `X` with the number of the robot that you are working with. Enter the password when requested (we'll tell you what this is in the lab).

1. The terminal prompt should change as follows:

        robot@dia-waffleX:~$  

    This indicates that you are now logged in to the computer on the robot (`dia-waffleX`) via the local username: `robot`.

1. Then, launch a `tmux` session to provide some advanced functionality for the remote session:

        [TERMINAL 1] $ tmux

    Any text in the terminal should now clear and a green banner should appear across the bottom of the terminal window indicating that you are now working within a `tmux` session. [tmux](https://github.com/tmux/tmux/wiki) gives us a more robust connection to the robot and you can find a (very quick) guide for how to work with it [here](Real-Robot-Tips#tmux). We will refer to this terminal window as **TERMINAL 1: TMUX 0** for the remainder of these instructions.

1. We need to launch the ROS Master and all the core packages on the robot that provide its basic functionality. We can do this using a single launch file located within a convenience package called `turtlebot3_bringup`, which is installed locally on the robot. Enter the following in **TERMINAL 1: TMUX 0**:

        [TERMINAL 1: TMUX 0] $ roslaunch turtlebot3_bringup turtlebot3_robot.launch

    > **Pro Tip:** *Alternatively, you could use one of [our handy bash aliases](Real-Robot-Tips#aliases) for this command instead.*

    Once you see a message containing the text:
        
        [INFO] [#####] Calibration End  

    then the robot core packages are up and running.

Job done. The ROS Master and the basic functionality on our robot are now up and running, so we can get to work.

## Lab Exercises

Over the next two pages you can find some lab exercises that you can run through to help you to familiarise yourself with the robots and how they work. Some of these may be familiar from Weeks 1-6: and here you will see how, with ROS, working in simulation or on a real robot works pretty much the same. 

To get you started, have a look at the ["Lab Exercises for Beginners"](Real-Robot-Lab-1) page now and, when you are happy with all that, you might like to move on to the ["Lab Exercises for Pros!"](Real-Robot-Lab-2) page.