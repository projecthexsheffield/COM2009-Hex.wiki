# Lab Exercises for Beginners

*If you've not attended a face-to-face COM2009 lab Session before, or if you didn't finish all the exercises on your first visit, then you should start here.*

## Lab 1 Contents
1. [Pre-requisites](#prereqs)
1. [Exercise 1: Observing your Robot's Environment](#ex1)
1. [Exercise 2: Driving your robot around using the keyboard](#ex2)
1. [Exercise 3: Using SLAM to Create a Map of the Environment](#ex3)
1. [Exercise 4: Writing your own ROS Nodes](#ex4)
1. [Finishing Up](#end)

<a name="prereqs" />

## Pre-requisites

Before you start, please review the [Getting Started](Real-Robot-Labs) page and make sure that:

1. [The laptop is in *Waffle Mode*](Real-Robot-Labs#waffle_mode)
1. [The laptop time has been synchronised](Real-Robot-Labs#ntp)
1. [The laptop is connected to the correct WiFi network](Real-Robot-Labs#dialab) 
1. [You have completed *all* of the **Getting Connected** steps](Real-Robot-Labs#connect) 

<a name="ex1" />

## Exercise 1: Observing your Robot's Environment

You may not be able to see the robot arena, or your robot, from where you are sitting in the computer room, so it's important to use some of the ROS tools that you will now be familiar with in order to keep an eye on the environment as you move the robot around.  Remember that there will be lots of other robots in the arena, so take care at all times!

1. First, open a new `tmux` tab on the robot using the `Ctrl+B`, `C` key combination (**[TERMINAL 1][TMUX 1]**).
1. Then, launch some of the camera nodes on the robot (and start publishing image data to ROS topics):

        [TERMINAL 1][TMUX 1] $ roslaunch turtlebot3_bringup turtlebot3_realsense.launch

    The message:

        [ INFO] [###.###]: RealSense Node Is Up!

    indicates that the camera nodes are up and running and image data is being streamed to ROS topics on the network.

1. Remember from [Week 3](Week-3#rviz) that *RViz* is a ROS tool that allows us to *visualise* the data being measured by a robot *in real-time*. This can be launched on the laptop as follows... Open a new terminal instance on the laptop (**[TERMINAL 3]**) and enter the following to launch Rviz and a model of the robot:

        [TERMINAL 3]: $ rosrun rviz rviz -d `rospack find turtlebot3_description`/rviz/model.rviz

    <p align="center">
      <img src="figures/f2f/rviz.png">
    </p>

1. Like we did in [Week 6](Week-6#viz), we can also use the `rqt_image_view` node to view live image data being streamed to ROS image topics. You could open another terminal instance on the laptop to launch this (**[TERMINAL 4]**):

        [TERMINAL 4] $ rosrun rqt_image_view rqt_image_view

    Select `/camera/color/image_raw` in the dropdown topic list to see the images being obtained and published by the robot's camera and associated camera nodes.

Use these tools to keep an eye on your robot's environment whilst performing the next exercise.

<a name="ex2" />

## Exercise 2: Driving your robot around using the keyboard

In simulation you used the `turtlebot3_teleop` package to drive your robot around in an empty world. This works in exactly the same way with a real robot in a real world!

1. Open a new tab in **[TERMINAL 2]** (which we will call **[TERMINAL 2][TAB 3]**) and enter exactly the same `roslaunch` command as you used in simulation to launch the `turtlebot3_teleop` node:

        [TERMINAL 2][TAB 3]: $ roslaunch turtlebot3_teleop turtlebot3_teleop_key.launch

1. Drive your robot around using the laptop keyboard (as you did in simulation) taking care to avoid any obstacles as you do!
1. Once you've spent a bit of time on this, close the process down by entering `Ctrl+C` in **[TERMINAL 2][TAB 3]** but leave the tab open.

<a name="ex3" />

## Exercise 3: Using SLAM to Create a Map of the Environment

Remember how [we used SLAM in Week 3 to create a map of a simulated environment](Week-3#slam)? We'll do this now on a *real robot* in a *real environment* (i.e. the arena in the computer room that you are currently sat in!)

1. Make sure that the ROS master is still up and running on the laptop in **[TERMINAL 2][TAB 1]**, and the robot packages are still running in the two `tmux` instances in **[TERMINAL 1]**.
1. Return to **[TERMINAL 2][TAB 2]** and enter `Ctrl+C` to stop the remote bringup processes that should still be running there  (if they aren't then that's fine, just leave it as it is).
1. Close down RViz and the `rqt_image_view` nodes running in **[TERMINAL 3]** and **[TERMINAL 4]** as well, you shouldn't need these for this.
1. Return to **[TERMINAL 2][TAB 2]** and enter the following command to launch all the necessary SLAM nodes on the laptop:

        [TERMINAL 2][TAB 2]: $ roslaunch turtlebot3_slam turtlebot3_slam.launch slam_methods:=gmapping

    This will launch RViz again, where you should now be able to see a model of the TurtleBot3 from a top-down view surrounded by green dots representing the real-time LiDAR data. The SLAM tools will already have begun processing this data to start building a map of the boundaries that are currently visible to your robot based on its position in the environment.

    <p align="center">
      <img src="figures/f2f/slam_start.png">
    </p>

    >**Note:** *To begin with your robot may just appear as a white shadow (similar to the left-hand image). It may take some time for the robot to render correctly (like the right-hand image) as the SLAM processes and data communications catch up with one another. This can sometimes take up to a minute or so, so please be patient! If - after 1 minute - nothing has happened, then speak to a GTA.*

1. Return to **[TERMINAL 2][TAB 3]**, launch the `turtlebot3_teleop` node again and start to drive the robot around *slowly* and *carefully* to build up a complete map of the area.

        [TERMINAL 2][TAB 3]: $ roslaunch turtlebot3_teleop turtlebot3_teleop_key.launch

    >**Note:** *It's best to do this slowly and perform multiple circuits of the whole area to build up a more accurate map.*

1. Once you are happy that your robot has built up a good map of its environment, you can save this map using the `map_server` package (again, in exactly the same way as you did in [Week 3](Week-3#slam)):
    1. First, create a new directory on the laptop to store your data in. Stop the `teleop` node in **[TERMINAL 2][TAB 3]** and stay in the same terminal instance to do this:

            [TERMINAL 2][TAB 3]: $ mkdir -p ~/com2009/2021/[your sheffield username]

    1. Then, use `rosrun` to *run* the `map_saver` node from the `map_server` package to save a copy of your map:

            [TERMINAL 2][TAB 3]: $ rosrun map_server map_saver -f ~/com2009/2021/[your sheffield username]/[map name]
        
        Replacing `[map name]` with an appropriate name for your map. This will create two files: a `[map name].pgm` and a `[map name].yaml` file, both of which contain data related to the map that you have just created.

    1. The `.pgm` file can be opened in `eog` on the laptop. Either navigate to the file in the Ubuntu File Explorer and double click it, or navigate to the file in the terminal and open it using `eog` that way. to view an image of the map you have just created.

1. Return to **[TERMINAL 2][TAB 2]** and close down SLAM by pressing `Ctrl+C`. The process should stop and RViz should close down.

<a name="ex4" />

## Exercise 4: Writing your own ROS Nodes

Have a go at writing a ROS node (in Python) to control your robot now. Why not try recreating [the `move_circle.py` node that you developed in Week 2](Week-2#ex_move_circle)? 

First, you will need to create a new ROS package on the laptop using `catkin_create_pkg`:

As you should know by now, you need to build ROS packages in the *Catkin Workspace* and develop your nodes within these packages. A Catkin Workspace exists on both the robot and laptop. On the laptop it's here:

    /home/robot/catkin_ws/src/

And on the robot it's here:

    /home/waffle/catkin_ws/src/

As far as ROS is concerned, it doesn't matter whether you run your nodes on the robot or the laptop, as all the messages on our ROS system are standardised and published to topics that are visible system-wide (as managed by the ROS Master). As a result, any nodes running on your robot or laptop can subscribe, or publish, to any topic message that they need to. When dealing with real-time control, it may be more effective to run nodes *locally* (i.e. on the robot) rather than *remotely* (from the laptop), but for simplicity, we recommend creating your package and developing your nodes on the laptop first and then you can transfer the package over to the robot later following the steps for [moving files and folders between filesystems](Real-Robot-Lab-How-Tos#moving_files), if you want to.

1. In **[TERMINAL 2][TAB 2]** navigate to the `catkin_ws/src/` directory on the laptop:

        [TERMINAL 2][TAB 2]: $ cd ~/catkin_ws/src

1. Use the `catkin_create_pkg` tool (as you have done in simulation) to create a new ROS package:

        [TERMINAL 2][TAB 2]: $ catkin_create_pkg [your sheffield username] rospy

1. Navigate to the `src` directory of the package that you have just created. Create a new Python file, make it executable, and start programming!

When you are ready, you can launch your node using the `rosrun` command (remember: `rosrun [package name] [script name]`), or you could *even* create a launch file to launch your node using `roslaunch` too.

<p align="center">
  <strong>Beginner Lab Exercises Complete, move on to the <a href="Real-Robot-Lab-2">"Lab Exercises for Pros!"</a> page or follow the steps below to shutdown your robot correctly before leaving.</strong>
</p>

<a name="end" />

## Finishing Up

1. First, close down all the active processes that are still running on both the laptop and the robot by checking through all of your open terminal windows/tabs (including all the active windows in `tmux`) and closing them down using `Ctrl+C`.
1. Disconnect from the `tmux` session running in **[TERMINAL 1]** by going to any of your `tmux` windows in **[TERMINAL 1]** and entering the `Ctrl+B`,`D` keyboard combination to disconnect and return to the `ssh` session.
1. Then, shutdown your robot by entering the following command in the ssh session in **[TERMINAL 1]**:

        [TERMINAL 1]: $ sudo shutdown -P now

    Enter the password when asked then wait for the `"Connection to dia-waffleY closed"` message.

1. Ask a GTA to then turn off your robot for you.
1. Finally, shutdown the laptop and leave it where it is on the workstation that you have been working at today.