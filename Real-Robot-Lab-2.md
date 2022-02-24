# Lab Exercises for Pros!

## Quick Links
* [Prerequisites](#prerequisites)
* [Exercise 1: Odometry-based navigation](#ex1)
* [Exercise 2: Object detection](#ex2)
* [Finishing Up](#end)

<!-- * [Exercise 3: Autonomous Navigation](#ex3) -->

<a name="prereqs" />

## Prerequisites

Before you start, please review the [Getting Started](Real-Robot-Labs) page and make sure that:

1. The laptop is in [*'Waffle Mode'*](Real-Robot-Labs#waffle_mode) and [*'Real-Robot Mode'*](Real-Robot-Labs#robot_mode).
1. You have [paired the laptop with the robot you are working with](Real-Robot-Labs#pairing).
1. The laptop is [connected to the correct WiFi network](Real-Robot-Labs#dialab).
1. You have [launched ROS on the Robot](Real-Robot-Labs#robot_bringup).

<a name="ex1" />

## Exercise 1: Odometry-based navigation

[The first exercise in Week 3](Week-3#ex1) required you to develop an odometry-based controller for your simulated robot, with the aim of making the robot follow a *square motion path*. Have a go at implementing this on a real robot now.

1. You should have created a package on one of the laptops in the previous session to develop your `move_circle.py` node. If you are working on the same laptop now then great, you can skip the rest of this step! If not, create a new package on your current laptop now:

    1. Follow [the steps from last time](Real-Robot-Labs-1#ex3) to create a new package on the laptop in front of you.

1. With your ROS package sorted, start programming your node:

    1. Perhaps a member of your team created a decent `move_square.py` node in the WSL-ROS environment in Week 3 that you could use for this?
    
    1. Failing that, use the [`move_square` template from Week 3](Week-3-Move-Square-Template) to help you get started on programming a new one from scratch.

<a name="ex2" />

## Exercise 2: Object detection

In [Week 6](Week-6) we developed some ROS nodes to analyse images from our simulated robot's camera, and we then enhanced this to allow our robot to detect coloured pillars in its simulated environment. Why not try doing a similar thing here and this time see if you can get your robot to detect some coloured pillars that we have here in the lab instead?!

There are a few things that you'll need to do (and a few things to be aware of) before you get started on this exercise:

1. First, you'll need to launch the camera nodes on the robot:

    1. Go to **TERMINAL 1** and open a new `tmux` tab on the robot using the `Ctrl+B`, `C` key combination (**TERMINAL 1: TMUX 1**).
    1. Then, launch the camera nodes on the robot:

            [TERMINAL 1: TMUX 1] $ roslaunch realsense2_camera rs_camera.launch

        (or [use the alias](Real-Robot-Tips#aliases))
    
1. When programming, remember to develop your ROS nodes inside the package that you created on the laptop (called `{your Sheffield username}`).

1. Use the [Object Detection Template](Week-6-Object-Detection) from Week 6 as a guide to help you. You'll need to modify this a bit for the real robot/laptop setup though:

    1. The real robot publishes its camera images to a topic with a slightly different name to that used in simulation. Use `rostopic list` to identify the correct camera image topic on the real robot, and adapt the `rospy.Subscriber()` in the Object Detection Node accordingly.

    1. Change the code to save images to an `images` directory in your `{your Sheffield username}` package, rather than the `~/myrosdata/week6_images/` folder that the template uses by default. 

    1. Determine the native dimensions of the images obtained by the real robot camera. The images are smaller than the ones we obtained in simulation, so you might want to adjust your crop dimensions accordingly.

1. Obtain some images and analyse them using the `image_colours.py` node from the `com2009_examples` package. This package is installed on the laptop, so you can execute it in exactly the same way as in Week 6, using `rosrun`.

1. Try to [define some image masks](Week-6#bw_and) so that your robot can detect one (or more) of the coloured pillars in the robot arena.

1. Copy across the `colour_search.py` node from the `com2009_examples` package into your own package `src` directory and see if you can get this working so that it makes the robot stop turning once it is facing a coloured pillar in the robot arena!

<!-- <a name="ex3" />

## Exercise 3: Autonomous Navigation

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

1. **How did your robot get on?**  **Did it reach the goal that you set?** **If not, why?** **Have a few more goes!**  -->

<p align="center">
  <strong>That's all we've got for now. Please follow the steps below to shutdown your robot correctly before leaving.</strong>
</p>

<a name="end" />

## Finishing Up

1. First, close down all the active processes that are still running on both the laptop and the robot by checking through all of your open terminal windows/tabs (including all the active windows in `tmux`) and closing them down using `Ctrl+C`.

1. Then, shutdown your robot by entering the following command in the `tmux` session running in **TERMINAL 1**:

        [TERMINAL 1: TMUX 0] $ off

    Enter the password when asked then wait for the `"Connection to dia-waffleX closed"` message.

1. Return your robot to a member of the teaching team.

1. Finally, shutdown the laptop and return that too.