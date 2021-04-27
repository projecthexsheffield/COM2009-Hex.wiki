# Lab Exercises for Pros!

*You've been here before haven't you? If you didn't finish all the exercises on your first visit then head back to the ["Lab Exercises for Beginners"](Real-Robot-Lab-1) page. If you're looking for something else to do, then continue reading...*

## Lab 2 Contents
1. [Pre-requisites](#prereqs)
1. [Exercise 1: Autonomous Navigation](#ex1)
1. [Exercise 2: Odometry-Based Navigation](#ex2)
1. [Exercise 3: Object Detection](#ex3)
1. [Finishing Up](#end)

<a name="prereqs" />

## Pre-requisites

Before you start, please review the [Getting Started](Real-Robot-Labs) page and make sure that:

1. [The laptop is in *Waffle Mode*](Real-Robot-Labs#waffle_mode)
1. [The laptop time has been synchronised](Real-Robot-Labs#ntp)
1. [The laptop is connected to the correct WiFi network](Real-Robot-Labs#dialab) 
1. [You have completed *all* of the **Getting Connected** steps](Real-Robot-Labs#connect) 

<a name="ex1" />

## Exercise 1: Autonomous Navigation

In [Week 3 of Lab Assignment 1](Week-3#auto_nav) you may have had a go at implementing Autonomous Navigation in a simulated environment using the *ROS Navigation Stack*.  You can now give this a go on a real robot too!

> **Note:** *Let us know when you are ready to have a go at this: we'll put your robot in a dedicated space where it's (hopefully) a bit quieter.*

You may remember that the navigation stack requires a map of an environment before it can navigate around.  We therefore need to generate this map first, using *SLAM*.

1. Return now to [the SLAM exercise from the first Real Robot Lab](Real-Robot-Lab-1#ex3) and follow all the steps in that Exercise to build a map of the environment that your robot is *now* located within. Make sure that you save this using the `map_saver` node, as instructed. Head back over here once you're done...
1. Make sure that the SLAM processes in **[TERMINAL 2][TAB 2]** are no longer running. The only ROS processes that should still be running now are `roscore` on the laptop (in **[TERMINAL 2][TAB 1]**) and the packages running on the robot in **[TERMINAL 1]**.
1. We will now launch the `turtlebot3_navigation` package using `roslaunch`, providing the location of the map that you have just created using SLAM. This next command is quite long, so make sure you use the whole thing to format your navigation command correctly:

        [TERMINAL 2][TAB 2]: $ roslaunch turtlebot3_navigation turtlebot3_navigation.launch map_file:=$HOME/com2009/2021/[your sheffield username]/[map name].yaml

1. RViz should then open up again, this time with a top-down view of your robot located within the map that you have just generated (shown in black).
1. The robot doesn't know where it is in relation to this map to begin with, so it will simply assume that it's right in the centre of the map to begin with. An initial *pose estimation* now needs to be performed in order to locate the robot roughly in the right position:
    1. Press the "2D Pose Estimate" button at the top of the RViz screen.
    1. Ignore all the real-time LiDAR data from your robot, the "heat map" and the green arrows for now, and focus on your map underneath. Move the cursor to the approximate point on this background map that your robot is actually positioned (you'll have to have a quick look in the arena to see where exactly the robot actually is).
    1. Press and hold the left mouse button and a large green arrow will appear.
    1. Whilst still holding down the left mouse button, rotate the green arrow to correspond to the direction that your robot is actually pointing (again, in relation to the background map).
    1. Let go of the left mouse button to set the initial robot pose and, if done correctly, the real-time LiDAR data (the green squares) should then lie more closely over the background map:  

1. We then need to move the robot around a bit to gather some more information about the environment so that the initial pose *approximation* that we just made can be iterated upon until a more accurate robot pose is determined. Remember from Week 3 that the cluster of small green arrows around the robot is the *localisation particle cloud* and the spread of this currently indicates that there is a great deal of uncertainty about the actual robot pose within the environment right now. We therefore need to reduce the scatter to reduce the uncertainty in the pose. In **[TERMINAL 2][TAB 3]**, launch the `turtlebot3_teleop` node and *slowly* move the robot around the environment until the particle cloud in the RViz window forms a smaller cluster underneath the robot:

1. Once you're happy that the robot now knows where it is and how it's orientated, it's time to make it move around on its own!
    1. Click the "2D Nav Goal" button.
    1. Move the cursor to the location on the map that you want the robot to move to.
    1. Click and hold the left mouse button and a large green arrow will appear again to indicate that the *position goal* has been set.
    1. Whilst still holding the left mouse button, rotate the green arrow around to set the desired *orientation goal* for the robot
    1. Release the mouse button to set the goal and your robot will then try its best to navigate to the destination autonomously.
    1. Watch how the robot gets on in the arena!

1. **How did your robot get on?**  **Did it reach the goal that you set?** **If not, why?** **Have a few more goes!** 

<a name="ex2" />

## Exercise 2: Odometry-Based Navigation

The first exercise in [Week 3 of Lab Assignment #1](Week-3#move_square) required you to develop an odometry-based controller for your simulated robot, with the aim of making the robot follow a *square motion path*. Have a go at implementing this in reality.

You may have created your own package on one of the laptops last time you were here to develop your `move_circle.py` node. You may not be working on the same laptop this time however, so you might need to create a new package on the laptop that you are currently working on before you can start programming your odometry-based control node. Follow [the steps from last time](Real-Robot-Labs-1#ex4) to create a new package on your current laptop.

Then start programming your node, perhaps using a `move_square.py` node that you may have already created during Lab Assignment #1, or using the [`move_square` template from Week 3](Week-3-Move-Square-Template) to help you get started.

<a name="ex3" />

## Exercise 3: Object Detection

In [Week 6 of Lab Assignment #1](Week-6) we developed some ROS nodes to analyse images from the robot's camera, and developed some algorithms to detect coloured pillars in a simulated environment. Why not try doing a similar thing here and this time see if you can get your robot to detect some coloured balls tat we have here in the lab instead?!

> **Note:** *Let us know when you are ready to have a go at this: we have a range of coloured balls for you to use to develop and test out your object detection algorithms.*

There are a few things that you'll need to do (and a few things to be aware of) before you get started on this exercise:
1. Don't worry about creating a new package, the one that you created in [Exercise 2 earlier](#ex2) will be fine: it doesn't matter that you won't have defined `cv_bridge`, `sensor_msgs` and `geometry_msgs` as dependencies.
1. You may wish to use the [Object Detection Template](Week-6-Object-Detection) from Week 6 as a guide to help you obtain and analyse images and get your image masking correct. As it is however, this node assumes that a directory is available on the filesystem that *does not exist on the laptop* that you are working on. You should use the directory that you will have created in [Exercise 1 earlier](#ex1) to store images on this laptop, ut you will need to change the file path definition in the `object_detection.py` node accordingly though.
1. The `image_colours.py` node from the `com2009_vision` package won't be available to you on the laptop either. You can however download and run it (using `rosrun`) from your own package (as created in [exercise 2 above](#ex2)) instead:
    1. The laptop will need to be connected back on to the *eduroam* WiFi network in order to access the internet, so you'll need to close down all the ROS processes that are running on the robot and laptop temporarily and break the connection to the robot while you do this. 
    1. Once connected to *eduroam*, navigate to the `src` folder of your package directory on the laptop:

            $ cd ~/catkin_ws/src/[your sheffield username]/src 

    1. Download the `image_colours.py` file into the `src` folder of your package directory using the following command:

            $ wget https://raw.githubusercontent.com/tom-howard/com2009_vision/master/src/image_colours.py

    1. While you're at it, it would also be worth grabbing the `colour_search.py` and `move_tb3.py` nodes from this package too:
        
            $ wget https://raw.githubusercontent.com/tom-howard/com2009_vision/master/src/colour_search.py
            $ wget https://raw.githubusercontent.com/tom-howard/com2009_vision/master/src/move_tb3.py
        
    1. Then, make sure that these are all executable on the laptop:

            $ chmod +x image_colours.py colour_search.py move_tb3.py

1. Once you've done all that then you're good to go again, so reconnect the laptop to *DIA-LAB* and follow [the steps above](#prereqs) to re-establish a connection to your robot.
1. You'll need to then enable the robot's camera by opening a new `tmux` tab on the robot (in **[TERMINAL 1]**) using the `Ctrl+B`, `C` key combination (this will be **[TERMINAL 1][TMUX 1]**).  Then, use the following `roslaunch` command to launch the camera nodes on the robot (and activate all the relevant camera image topics on the ROS network):

        [TERMINAL 1][TMUX 1] $ roslaunch turtlebot3_bringup turtlebot3_realsense.launch

    The message:

        [ INFO] [###.###]: RealSense Node Is Up!

    indicates that the camera nodes are up and running and image data is being streamed to ROS topics on the network.

1. One further thing to be aware of when working on this exercise is that the camera image topic *names* used by the robot here are slightly different to those used on the simulated robot. The topics that you will probably be most interested in here are: 

        /camera/color/image_raw

    or perhaps:

        /camera/color/image_raw/compressed

    Run `rostopic info` on these to check the message types used by these topics - ***do these look familiar?***

Using all the resources that you should now have available to you on the laptop, and using the [Week 6 Lab Material](Week-6) as a guide, see if you can get the `colour_search.py` node (that now exists in your package's `src` directory) working so that it makes the robot stop turning once it is facing a coloured ball.

<p align="center">
  <strong>Beginner Lab Exercises Complete, move on to the <a href="Real-Robot-Lab-2.md">"Lab Exercises for Pros!"</a> page or follow the steps below to shutdown your robot correctly before leaving.</strong>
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