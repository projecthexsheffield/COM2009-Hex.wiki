# Lab Exercises for Beginners

## Quick Links
* [Pre-requisites](#prereqs)
* [Exercise 1: Observing your Robot's Environment](#ex1)
* [Exercise 2: Driving your robot around using the keyboard](#ex2)
* [Exercise 3: Using SLAM to Create a Map of the Environment](#ex3)
* [Exercise 4: Writing your own ROS Nodes](#ex4)
* [Finishing Up](#end)

<a name="prereqs" />

## Pre-requisites

Before you start, please review the [Getting Started](Real-Robot-Labs) page and make sure that:

1. The laptop is in [*'Waffle Mode'*](Real-Robot-Labs#waffle_mode) and [*'Real-Robot Mode'*](Real-Robot-Labs#robot_mode).
1. You have [paired the laptop with the robot you are working with](Real-Robot-Labs#pairing).
1. The laptop is [connected to the correct WiFi network](Real-Robot-Labs#dialab).
1. You have [launched ROS on the Robot](Real-Robot-Labs#robot_bringup).

<a name="ex1" />

## Exercise 1: Observing your Robot's Environment

You may not be able to see the robot arena, or your robot, from where you are sitting in the computer room, so it's important to use some of the ROS tools that you will now be familiar with in order to keep an eye on the environment as you move the robot around.  Remember that there may well be lots of other robots in the arena, so take care at all times!

1. First, open a new `tmux` tab on the robot using the `Ctrl+B`, `C` key combination. We'll call this one **TERMINAL 1: TMUX 1** ([see here for some tips for using Tmux](Real-Robot-Tips#tmux)).
1. Then, launch some of the camera nodes on the robot (and start publishing image data to ROS topics):

        [TERMINAL 1: TMUX 1] $ roslaunch realsense2_camera rs_camera.launch

    > **Pro Tip:** *We've got [an alias for that one too](Real-Robot-Tips#aliases)!*
    
    You may see some warnings when you execute this launch command, but - in most circumstances - it's OK to ignore them, so just carry on for now.

1. [Remember from Week 3](Week-3#rviz) that *RViz* is a ROS tool that allows us to *visualise* the data being measured by a robot *in real-time*. This can be launched on the laptop, but first we need to launch a bringup package on the laptop in order for RViz to be able to render a model of our robot correctly. On the laptop, open a terminal instance, which we'll call **TERMINAL 2**, and enter the following command:

        [TERMINAL 2] $ roslaunch turtlebot3_bringup turtlebot3_remote.launch

    (or use [one of our aliases again](Real-Robot-Tips#aliases)!)

1. Then, open up another terminal instance (**TERMINAL 3**) and launch RViz with the following command (or, [if you're catching on by now](Real-Robot-Tips#aliases)):

        [TERMINAL 3]: $ rosrun rviz rviz -d `rospack find turtlebot3_description`/rviz/model.rviz

    <p align="center">
      <img src="figures/f2f/rviz.png">
    </p>

1. Like we did in [Week 6](Week-6#viz), we can also use the `rqt_image_view` node to view live image data being streamed to ROS image topics. You could open another terminal instance on the laptop to launch this (**TERMINAL 4**):

        [TERMINAL 4] $ rosrun rqt_image_view rqt_image_view

    Select `/camera/color/image_raw` in the dropdown topic list to see the images being obtained and published by the robot's camera!

Use these tools to keep an eye on your robot's environment whilst performing the next exercise...

<a name="ex2" />

## Exercise 2: Driving your robot around using the keyboard

In simulation you used the `turtlebot3_teleop` package to drive your robot around in an empty world. This works in exactly the same way with a real robot in a real world!

1. Open a new tab in **[TERMINAL 2]** (which we will call **TERMINAL 2: TAB 2**) and enter exactly the same `roslaunch` command as you used in simulation to launch the `turtlebot3_teleop` node:

        [TERMINAL 2: TAB 2]: $ roslaunch turtlebot3_teleop turtlebot3_teleop_key.launch

1. Drive your robot around using the laptop keyboard (as you did in simulation) taking care to avoid any obstacles as you do!
1. Once you've spent a bit of time on this, close the teleop node down by entering `Ctrl+C` in **TERMINAL 2: TAB 2**, but leave the tab open.

<a name="ex3" />

## Exercise 3: Using SLAM to Create a Map of the Environment

Remember how [we used SLAM in Week 3 to create a map of a simulated environment](Week-3#slam)? We'll do this now on a *real robot* in a *real environment*!

1. Make sure that the robot packages are still running in the two `tmux` instances in **TERMINAL 1**.
1. Return to **TERMINAL 2: TAB 1** and enter `Ctrl+C` to stop the bringup processes that should still be running there (if they aren't then that's fine, just leave it as it is).
1. Close down RViz and the `rqt_image_view` nodes running in **TERMINAL 3** and **TERMINAL 4** as well, you shouldn't need these for this.
1. Return to **TERMINAL 2: TAB 1** and enter the following command to launch all the necessary SLAM nodes on the laptop:

        [TERMINAL 2: TAB 1]: $ roslaunch turtlebot3_slam turtlebot3_slam.launch

    This will launch RViz again, where you should now be able to see a model of the TurtleBot3 from a top-down view surrounded by green dots representing the real-time LiDAR data. The SLAM tools will already have begun processing this data to start building a map of the boundaries that are currently visible to your robot based on its position in the environment.

    <p align="center">
      <img src="figures/f2f/slam_start.png">
    </p>

    > **Note:** *To begin with your robot may just appear as a white shadow (similar to the left-hand image). It may take some time for the robot to render correctly (like the right-hand image) as the SLAM processes and data communications catch up with one another. This can sometimes take up to a minute or so, so please be patient! If - after a minute - nothing has happened, then speak to a member of the teaching team.*

1. Return to **TERMINAL 2: TAB 2**, launch the `turtlebot3_teleop` node again and start to drive the robot around *slowly* and *carefully* to build up a complete map of the area.

    > **Note:** *It's best to do this slowly and perform multiple circuits of the whole area to build up a more accurate map.*

1. Once you are happy that your robot has built up a good map of its environment, you can save this map using the `map_server` package (again, in exactly the same way as you did in [Week 3](Week-3#slam)):

    TODO from here:::

    1. First, create a new directory on the laptop to store your data in. Stop the `teleop` node in **TERMINAL 2: TAB 2** and stay in the same terminal instance to do this:

            [TERMINAL 2: TAB 2]: $ mkdir -p ~/myrosdata/{your sheffield username}

    1. Then, use `rosrun` to *run* the `map_saver` node from the `map_server` package to save a copy of your map:

            [TERMINAL 2: TAB 2]: $ rosrun map_server map_saver -f ~/myrosdata/{your sheffield username}/{map name}
        
        Replacing `{map name}` with an appropriate name for your map. This will create two files: a `{map name}.pgm` and a `{map name}.yaml` file, both of which contain data related to the map that you have just created.

    1. The `.pgm` file can be opened in `eog` on the laptop. Either navigate to the file in the Ubuntu File Explorer and double click it, or navigate to the file in the terminal and open it using `eog` that way. to view an image of the map you have just created.

1. Return to **TERMINAL 2: TAB 1** and close down SLAM by pressing `Ctrl+C`. The process should stop and RViz should close down.

<a name="ex4" />

## Exercise 4: Writing your own ROS Nodes

Have a go at writing a ROS node (in Python) to control your robot now. Why not try recreating [the `move_circle.py` node that you developed in Week 2](Week-2#ex4)? 

First, you will need to create a new ROS package on the laptop using `catkin_create_pkg`. As you should know by now, you need to build ROS packages in the *Catkin Workspace* and develop your nodes within these packages. A Catkin Workspace exists on the laptop here:

    /home/student/catkin_ws/

... and you should create your package in its `src` directory, which you can navigate to using `cd` and the home alias (`~`):

    $ cd ~/catkin_ws/src/

> **Note:** *For simplicity, we recommend that you create and execute ROS nodes on the laptop, but [it is also possible to work directly on the robot too](Real-Robot-Tips#running_on_robot).*

1. In **TERMINAL 2: TAB 2** navigate to the Catkin Workspace `src` directory:

        [TERMINAL 2: TAB 2]: $ cd ~/catkin_ws/src/

1. Use the `catkin_create_pkg` tool (as you have done in simulation) to create a new ROS package:

        [TERMINAL 2: TAB 2]: $ catkin_create_pkg {your package name} rospy

1. Run CMake on this:

        [TERMINAL 2: TAB 2]: $ catkin build {your package name}

    ... and then re-source your environment:

        [TERMINAL 2: TAB 2]: $ src

1. Navigate to the `src` directory of the package that you have just created. Create a new Python file, make it executable, and start programming!

When you are ready, you can launch your node using the `rosrun` command (remember: `rosrun {your package name} {script name}`), or you could *even* create a launch file to launch your node using `roslaunch` too.

<p align="center">
  <strong>Beginner Lab Exercises Complete, move on to the <a href="Real-Robot-Lab-2">"Lab Exercises for Pros!"</a> page or follow the steps below to shutdown your robot correctly.</strong>
</p>

<a name="end" />

## Finishing Up

1. First, close down all the active processes that are still running on both the laptop and the robot by checking through all of your open terminal windows/tabs (including all the active windows in `tmux`) and closing them down using `Ctrl+C`.

1. Then, shutdown your robot by entering the following command in the `tmux` session running in **TERMINAL 1**:

        [TERMINAL 1: TMUX 0]: $ off

    Enter the password when asked then wait for the `"Connection to dia-waffleX closed"` message.

1. Return your robot to a member of the teaching team.

1. Finally, shutdown the laptop and return that too.