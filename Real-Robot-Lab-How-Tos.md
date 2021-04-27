# How-Tos

## Contents
1. [Using `tmux`](#tmux)
1. [Moving files between the Laptop and Robot](#moving_files)
    1. [Copy a file from the Laptop to the Robot](#laptop_to_robot)
    1. [Copy a file from the Robot to the Laptop](#robot_to_laptop)
    1. [Copy a folder (from the Laptop to the Robot)](#directories_to_robot)

<a name="tmux" />

## Using `tmux`

<p align="center" >
  <img src="figures/f2f/tmux.png">
</p>

The keyboard commands in `tmux` must be prefixed with `Ctrl+B`, followed by the *command key* for the action that you want to perform. Press `Ctrl+B` simultaneously, release and *then* press the command key. Some useful commands are as follows, with [a full list available on the tmux manual pages](http://man.openbsd.org/OpenBSD-current/man1/tmux.1):

* `Ctrl+B`,`C`: Create a new window
* `Ctrl+B`,`N`: Move to the next window (right)
* `Ctrl+B`,`P`: Move to the previous window (left)
* `Ctrl+B`,`[0 to 9]`: Select window by index 0 to 9
* `Ctrl+B`,`&`: Close the current window
* `Ctrl+B`,`D`: Disconnect from the tmux session

<a name="moving_files" />

## Moving files between the Laptop and Robot

The laptop and robot will communicate with one another on their own ROS network. In theory then, you can run nodes directly on the laptop in order to control the robot, but you can also run nodes and create packages on the robot filesystem too.  If you want to transfer a file/script and run it locally (on the robot), or copy some data back from the robot to the laptop, then use `scp` as follows:

<a name="laptop_to_robot" />

### Copy a file from the Laptop to the Robot

1. Open a terminal window on the laptop and navigate to the location of the file that you want to transfer:

        $ cd path/to/file

1. To transfer this file to the robot filesystem use `scp` as follows:

        $ scp [file] waffle@dia-waffleX:/home/waffle/[location]/[file]

    Where `[file]` is the name of the file that you want to copy, `dia-waffleY` is the name of [the robot that your laptop is paired to](Real-Robot-Labs#pairing) and `[location]` is the path to the directory you want to copy the file to on the robot's filesystem (note that this is relative to the home directory of the robot: `/home/waffle/...`).

1. Then, enter the password for the robot when asked and the transfer process will start.

<a name="robot_to_laptop" />

### Copy a file from the Robot to the Laptop

The same works the other way, if you want to copy a file *back* from the robot to the laptop (via a terminal instance running on the laptop):

    $ scp waffle@dia-waffleY:/home/waffle/[location]/[file] /home/robot/[file] 

You may be asked to enter the password for the robot again.

(Confusingly, the laptop username is `robot` hence the home directory on the laptop is `/home/robot/`)

<a name="directories_to_robot" />

### Copy a folder (from the Laptop to the Robot)

To copy a folder (directory) from the laptop to the robot, use the `-r` option with `scp`:

    $ scp -r path/to/directory waffle@dia-waffleY:/home/waffle/[location]/