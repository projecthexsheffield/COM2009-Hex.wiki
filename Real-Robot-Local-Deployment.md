# Creating and Executing ROS Nodes Locally

## Quick Links

* [Pre-requisites](#pre-requisites)
* [Overview](#overview)
* [Working on the Robot using VS Code (from a Robot Laptop)](#working-on-the-robot-using-vs-code-from-a-robot-laptop)
    * [Launching an `ssh` session](#launching-an-ssh-session)
    * [Accessing the Robot's Filesystem](#accessing-the-robots-filesystem)
    * [Working in the Terminal](#working-in-the-terminal)
    * [Invoking CMake](#invoking-cmake)
* [Connecting to the robot from another device](#connecting-to-the-robot-from-another-device)
* [Moving files between the Laptop and Robot](#moving-files-between-the-laptop-and-robot)
    * [Copying a file from the Laptop to the Robot](#copying-a-file-from-the-laptop-to-the-robot)
    * [Copying a file from the Robot to the Laptop](#copying-a-file-from-the-robot-to-the-laptop)
    * [Copying a folder from the Laptop to the Robot](#copying-a-folder-from-the-laptop-to-the-robot)

## Pre-requisites

Before you can execute any of your own nodes on the robot, ROS and the core functionality for the robot must be launched. [We explained how to do this here](Real-Robot-Labs#launching-ros-on-the-robot), but essentially, all you need to do is make sure that you run the following command in a terminal instance (on the robot):

    [ROBOT TERMINAL] $ roslaunch turtlebot3_bringup turtlebot3_robot.launch

(**Advanced:** *You could also create a launch file (inside your own package) that launches your own ROS nodes **as well as** the `turtlebot3_robot.launch` bringup file at the same time...)*

## Overview

In certain situations, you might want to try executing nodes directly on the robot (i.e. *"locally"*). Bear in mind though that the robots run a headless operating system and therefore cannot run any graphical applications. You therefore won't be able to execute any nodes on the robot that require RViz, Gazebo or anything rqt-based. Any nodes requiring this sort of functionality should be executed *remotely* on the *Robot Laptops* instead.

For reliability, it may be more effective to run nodes *locally* (i.e. on the robot) rather than *remotely* (on the laptop), for certain tasks. Such tasks might include:

1. A basic velocity control node (such as [the `move_circle.py` node from Week 2](Week-2#ex4)).
1. An odometry-based, closed-loop velocity control node (such as [the `move_square.py` node from Week 3](Week-3#ex1)).
1. An object avoidance node that uses LiDAR data as a feedback signal.
1. On-board object detection that doesn't use any of the `cv2` image display functions (e.g. `cv2.imshow()`)

In any case, to deploy locally you will need to connect to the robot's filesystem and either develop nodes on there, or copy nodes across that you have already created. We can do this using VS Code and [the Remote - SSH extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh), which is detailed as follows. 

> **Note:** *For the most part, we assume that you wil be doing this using one of the lab Robot Laptops, but it is possible to also connect to the robot via a DIA-CR3 workstation or your own machine. See [the section below for more details](#connecting-to-the-robot-from-another-device).*

<a name="vscode_remote" />

## Working on the Robot using VS Code (from a Robot Laptop)

### Launching an `ssh` session 

1. First, **make sure that the laptop is connected to the DIA-LAB WiFi network**!

1. Launch VS Code by clicking the icon in the favourites bar on the left-hand-side of the laptop screen, or by typing `code ~` in any terminal.

1. Click the green icon in the bottom left-hand corner of the VS Code screen:

    <p align="center">
      <img height=30 src="figures/rr/vscode_remote_icon.png">
    </p>

1. A menu should appear at the top of the screen, select `Connect to Host...`.

    <p align="center">
      <img width=500 src="figures/rr/vscode_rssh1_connect_to_host.png">
    </p>

1. Enter the details of the robot that you are trying to connect to, exactly the same way as you would when trying to establish an `ssh` connection from a terminal: `robot@dia-waffleX`

    ... replacing `X` with the number of the robot, as printed on its body. 

    Hit `Enter` and a new VS Code instance should launch.

1. In the new VS Code Instance a message should appear:

    <p align="center">
      <img width=500 src="figures/rr/vscode_rssh2_confirm.png">
    </p>

    Hit `Enter` or click the `"Continue"` button.

1. Enter the password for the robot user account, when prompted (we'll tell you what this is in the lab!)

1. If the connection was successful, the green "Remote" icon in the bottom left-hand corner of the VS Code screen should now look something like this:

    <p align="center">
      <img height=30 src="figures/rr/vscode_rssh3_connected.png">
    </p>

### Accessing the Robot's Filesystem

1. Access the robot's filesystem by:
    1. Clicking the "Explorer" icon in the left-hand toolbar (or use the `Ctrl+Shift+E` keyboard shortcut),
    1. Clicking the blue `"Open Folder"` button,
    1. Clicking `"OK"` to select the default `/home/robot/` filesystem location (the *"home"* folder).

    <p align="center">
      <img width=600 src="figures/rr/vscode_rssh4_file_explorer.png">
    </p>

1. Finally, a trust popup may appear. Click the checkbox to `"Trust the authors of all files in the parent folder 'home'"` and then click the blue `"Yes, I trust the authors"` button. 

    <p align="center">
      <img width=500 src="figures/rr/vscode_rssh5_trust.png">
    </p>


### Working in the Terminal

You can launch any number of terminal instances on the robot from within VS Code by going to the `"Terminal"` menu at the top of the screen and selecting `"New Terminal"`.

From here you can navigate the robot's filesystem, run commands and launch ROS applications exactly as you have done on the Robot Laptop and within WSL-ROS.

> **Remember:** *Before you try to launch any of your own ROS nodes on the robot, you will need to [make sure ROS and the core robot packages are all up and running](Real-Robot-Labs#launching-ros-on-the-robot)!*

There is a Catkin Workspace on the robot, which you can access in exactly the same was as you do on the laptop (and, indeed, a WSL-ROS instance):

    $ cd ~/catkin_ws/src

From here you can create a package on the robot filesystem using the `catkin_create_pkg` tool, in exactly the same way as you have done many times now throughout this course. 

    $ catkin_create_pkg {package name} rospy {other dependencies}

### Invoking CMake

**There is one key difference when working on the robot!**

So far, we have used `catkin build` to build our ROS packages, but this tool doesn't exist on the robot! Instead, you'll need to use `catkin_make`.

In order for this to work however, **you must be located in the *root* of the Catkin Workspace**:

    $ cd ~/catkin_ws && catkin_make

You can then re-source the environment using the same alias as we have used on the laptop and in WSL-ROS:

    $ src

## Connecting to the robot from another device

It's also possible to do all of the above from another device such as a Diamond Computer Room Workstation, or your own machine, provided:

* The device is connected to the *"eduroam"* WiFi network.
* VS Code is installed.
* The [VS Code "Remote - SSH" extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh) is installed.

Follow [the same steps as above](#vscode_remote) to connect to the robot that you are working with.

When establishing the connection, you may be asked to `"Select the platform of the remote host"`, and should select `"Linux"` here.

> **Note:** *When connecting in this way, you will only be able to run ROS applications **locally** (i.e. on the robot directly).* 

<a name="moving_files" />

## Moving files between the Laptop and Robot

Moving files between the robot and the laptop can be done via a terminal instance using the `scp` command. The following sections provide a brief overview of how to do this for a few different scenarios.

> **Note:** *The following should all be carried out from a terminal instance running **on the laptop**!*

<a name="laptop_to_robot" />

### Copying a file from the Laptop to the Robot

1. Open a terminal window **on the laptop** and navigate to the location of the file that you want to transfer:

        $ cd ~/{file location}

1. To transfer this file to the robot filesystem use `scp` as follows:

        $ scp {file} robot@dia-waffleX:/home/robot/{robot location}/

    Where `{file}` is the name of the file that you want to copy, `dia-waffleX` is the name of the robot that you are working with and `{robot location}` is the path to the directory you want to copy the file to on the robot's filesystem (note that this must exist within the home directory of the robot: `/home/robot/...`).

1. Then, enter the password for the robot when asked and the transfer process will start.

<a name="robot_to_laptop" />

### Copying a file from the Robot to the Laptop

The same works the other way, if you want to copy a file *back* from the robot to the laptop (**via a terminal instance running on the laptop**):

    $ scp robot@dia-waffleX:/home/robot/{robot location}/{file} /home/student/{laptop location}/

You may be asked to enter the password (for the *robot user account*) again.

**Remember:**

* The user account that you are working with on the laptop is *'student'* hence the home directory on the laptop is `/home/student/`.
* The user account that we work with on the robot is *'robot'*, and so the home directory on the robot's filesystem is `/home/robot/`.

<a name="dir_to_robot" />

### Copying a folder from the Laptop to the Robot

To copy a folder (directory) from the laptop to the robot, use the `-r` option with `scp`:

    $ scp -r {path to directory} robot@dia-waffleX:/home/robot/{directory}/

The same works the other way around too (similarly to [copying a file from robot to laptop](#robot_to_laptop))