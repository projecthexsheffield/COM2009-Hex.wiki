# Tips & Tricks 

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

