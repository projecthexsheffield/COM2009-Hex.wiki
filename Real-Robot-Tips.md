## Quick Links

* [Some Handy Bash Aliases](#aliases)
* [Using `tmux`](#tmux)
* [Creating and Executing ROS Nodes Locally](#running_on_robot)
    * [Accessing the Robot Filesystem using VS Code](#vscode_remote)
    * [Moving files between the Laptop and Robot](#moving_files)

<a name="aliases" />

## Some Handy Bash Aliases

| Alias | Full Command | Context |
| :--- | :--- | :--- |
| `tb3_bringup` | `roslaunch turtlebot3_bringup turtlebot3_robot.launch` | Robot |
| `tb3_camera` | `roslaunch realsense2_camera rs_camera.launch` | Robot |
| `tb3_bringup` | `roslaunch turtlebot3_bringup turtlebot3_remote.launch` | Laptop |
| `tb3_rviz` | ``rosrun rviz rviz -d `rospack find turtlebot3_description`/rviz/model.rviz`` | Laptop |
| `tb3_teleop` | `roslaunch turtlebot3_teleop turtlebot3_teleop_key.launch` | Laptop |
| `tb3_slam` | `roslaunch turtlebot3_slam turtlebot3_slam.launch` | Laptop |

<a name="tmux" />

## Using `tmux`

<p align="center" >
  <img src="figures/f2f/tmux.png">
</p>

The keyboard commands in `tmux` must be prefixed with `Ctrl+B`, followed by the *command key* for the action that you want to perform. Press `Ctrl+B` simultaneously, release and *then* press the command key. Some useful commands are as follows, with [a full list available on the tmux manual pages](http://man.openbsd.org/OpenBSD-current/man1/tmux.1):

* `Ctrl+B`,`C`: Create a new window
* `Ctrl+B`,`N`: Move to the next window (right)
* `Ctrl+B`,`P`: Move to the previous window (left)
* `Ctrl+B`,`{0 to 9}`: Select window by index 0 to 9
* `Ctrl+B`,`&`: Close the current window
* `Ctrl+B`,`D`: Disconnect from the tmux session

<a name="running_on_robot" />

## Creating and Executing ROS Nodes Locally

In certain situations, you might want to try executing nodes directly on the robot (i.e. *"locally"*). Bear in mind though that the robots run a headless operating system and therefore cannot run any graphical applications. You therefore won't be able to execute any nodes on the robot that require RViz, Gazebo or anything rqt-based. Any nodes requiring this sort of functionality should be executed on the *Robot Laptops* instead.

For reliability, it may be more effective to run nodes *locally* (i.e. on the robot) rather than *remotely* (on the laptop), for certain tasks, e.g:

1. A basic velocity control node (such as [the `move_circle.py` node from Week 2](Week-2#ex4)).
1. An odometry-based, closed-loop velocity control node (such as [the `move_square.py` node from Week 3](Week-3#ex1)).
1. An object avoidance node that uses LiDAR data as a feedback signal.
1. On-board object detection that doesn't use any of the `cv2` image display functions (e.g. `cv2.imshow()`)

You'll therefore need to connect to the robot's filesystem and either develop nodes on there, or copy nodes across that you have already created. We can do this using VS Code on the Robot Laptops, which is explained below. 

> **Note:** *If you want to be able to connect to a robot's filesystem from a DIA-CR3 workstation (or other device) then [see here]().*



You can navigate the filesystem on the robot from a tmux session. There is a Catkin Workspace on the robot, which you can access in exactly the same was as you do on the laptop (and, indeed, in a WSL-ROS instance):

    $ cd ~/catkin_ws/src

From here you can create a package on the robot filesystem using the `catkin_create_pkg` tool, in exactly the same way as you have done many times now throughout this course. 

    $ catkin_create_pkg {package name} rospy {other dependencies}

The only difference when doing this on the robot comes when invoking CMake to build your package. The `catkin build` tool doesn't exist here and, instead, we must use the `catkin_make` command. In order for this to work however, **you must be located in the *root* of the Catkin Workspace**:

    $ cd ~/catkin_ws && catkin_make

You can then re-source the environment using the same alias as we have used in WSL-ROS and on the laptop:

    $ src

In the following sections we look at how you can use VS Code on the laptop to work remotely on the robot filesystem (using `ssh`), and we also explain how to transfer files and folders from the laptop to the robot (and visa versa) directly from the terminal.

<a name="vscode_remote" />

### Accessing the Robot Filesystem using VS Code

You can follow these steps to access the robot's file system on any device 

| |
| :---: |
| *This bit isn't quite ready yet, sorry!* |
| |

<a name="moving_files" />

### Moving files between the Laptop and Robot

If you want to transfer a file/script and run it locally (on the robot), or copy some data back from the robot to the laptop, then use `scp` as follows:

<a name="laptop_to_robot" />

#### Copying a file from the Laptop to the Robot

1. Open a terminal window on the laptop and navigate to the location of the file that you want to transfer:

        $ cd path/to/file

1. To transfer this file to the robot filesystem use `scp` as follows:

        $ scp {file} robot@dia-waffleX:/home/robot/{location}/

    Where `{file}` is the name of the file that you want to copy, `dia-waffleX` is the name of [the robot that your laptop is paired to](Real-Robot-Labs#pairing) and `{location}` is the path to the directory you want to copy the file to on the robot's filesystem (note that this must exist within the home directory of the robot: `/home/robot/...`).

1. Then, enter the password for the robot when asked and the transfer process will start.

<a name="robot_to_laptop" />

#### Copy a file from the Robot to the Laptop

The same works the other way, if you want to copy a file *back* from the robot to the laptop (via a terminal instance running on the laptop):

    $ scp robot@dia-waffleX:/home/robot/{location}/{file} /home/student/{location}/

You may be asked to enter the password (for the robot user account) again.

Remember, the user account that you are working with on the laptop is *'student'* hence the home directory on the laptop is `/home/student/`. The user account that we work with on the robot is *'robot'*, and so the home directory on the robot's filesystem is `/home/robot/`.

<a name="dir_to_robot" />

#### Copy a folder (from the Laptop to the Robot)

To copy a folder (directory) from the laptop to the robot, use the `-r` option with `scp`:

    $ scp -r {path to directory} robot@dia-waffleX:/home/robot/{location}/

The same works the other way around too (similarly to [copying a file from robot to laptop](#robot_to_laptop))