# Week 3: Odometry-Based Navigation and SLAM

*You should be able to complete this week's work within the allotted 2-hour lab session.*

> **Note:** *There are **two** intensional errors planted in this week's lab material!  Can you find them and work out how to fix them?!*

## Introduction

This week you will have a go at implementing an odometry-based navigation node to control your robot and, through this, you will observe the limitations of this type of control method.  You will then explore another data-stream that is available on the TurtleBot3 robot that can also be used to aid navigation.  You will then leverage some existing ROS libraries and TurtleBot3 packages to observe more advanced navigation methods in action.

### Intended Learning Outcomes

By the end of this week's lab session, you will be able to:
1. Implement closed-loop (odometry-based) control of a robot through development of a Python publisher-subscriber node.
1. Explain the limitations of Odometry-based motion control methods, and identify additional feedback signals that can be used to enhance this. 
1. Interpret the data that is published to the `/scan` topic and use existing ROS tools to visualise this.
1. Use existing ROS tools to implement SLAM and make a robot navigate an environment *autonomously*.
1. Explain how these tools are implemented and what information is required in order to make them work.

## Getting Started

Launch your WSL-ROS environment by running the WSL-ROS shortcut in the Windows Start Menu (if you haven't already done so).  After a minute or two the *Windows Terminal* app should launch with an *Ubuntu terminal instance* ready to go (**TERMINAL 1**).

### Restoring your Environment

Remember that any work that you do within this WSL-ROS Environment will not be preserved between sessions or across different University computers.  You should have run the `rosbackup.sh` tool at the end of last week's session to backup your home directory to your University U: Drive.  Restore this now before you start on this week's work by running the following command in **TERMINAL 1**:

    [TERMINAL 1] $ rosrestore.sh

### Launching the Robot Simulation

You should know exactly how to do this now but, just to re-iterate, enter the following into **TERMINAL 1**:
        
    [TERMINAL 1] $ roslaunch turtlebot3_gazebo turtlebot3_empty_world.launch
    
...which will launch a Gazebo simulation of a TurtleBot3 Waffle in an empty world:

<p align="center">
  <img src="figures/common/gazebo_tb3_emptyworld.png">
</p>

## Odometry-based Navigation

In [last week's session](Week-2#ex_move_circle) you created a Python node to make your robot move using *open-loop control*, that is: you published velocity commands to the `/cmd_vel` topic to make your robot follow a circular motion path.  **How do you know if your robot actually achieved this though?**  **In a real-world environment, what external factors might result in your robot *not* achieving its desired trajectory?**

Last week you also learnt about [Robot Odometry](Week-2#odometry), which is published by the robot to inform us of its *position* and *orientation* in the environment.  Remember that this is determined by a process called *"dead-reckoning"*, and so it's only really an approximation, but it's a fairly good one in any case, and we can use this as a feedback signal to understand if our robot is moving in the way that we expect it to.  We can therefore enhance the `/cmd_vel` publisher node from last week to also subscribe to the `/odom` topic, thus improving the navigation capabilities of the node through implementation of basic *closed-loop control*.

#### Exercise 1: Make your robot follow a *Square* motion path

1. Launch a new terminal instance (**TERMINAL 2**).
1. In **TERMINAL 2**, navigate to the `nav_exercise` package that you created [last week](Week-2#ex_odom_sub).
1. Navigate to the package `src` directory.  Use the `touch` command to create a new file called `move_square.py`:
    
        [TERMINAL 2] $ touch move_square.py

1. Then make this file executable using the `chmod` command:

        [TERMINAL 2] $ chmod +x move_square.py

1. Launch the newly created file in Atom:

        [TERMINAL 2] $ atm move_square.py

1. We have put together a template to help you with this exercise.  Copy and paste the code from [here](Week-3-Move-Square-Template) into the new file to get you started.
1. Run the code as it is to see what happens.
1. Now adapt the code to make your robot follow a **square motion path of 0.3m x 0.3m dimensions**:
    * The robot's odometry will tell you how much the robot has moved and/or rotated, and so you should use this information to achieve the desired motion path. 
    * Your Python node will therefore need to *subscribe* to the `/odom` topic as well as *publish* to `/cmd_vel`.
1. Adapt the node further to make the robot automatically stop once it has performed two complete loops.
1. Make a launch file for this node, launch it using `roslaunch` and observe the outcome!

After following a square motion path twice, your robot should now have stopped in the same place as it started. **Is this the case, or is there a difference?**  **If you have observed any discrepancies what might be the reason(s) for these?**

## Laser Displacement Data and The LiDAR Sensor

Odometry is really important for robot navigation, but it can be subject to drift and accumulated error over time, as you will likely have observed in the previous exercise.  Fortunately, we have another sensor on-board our robot which provides even richer information about its environment and we can use this to supplement the odometry information to enhance its navigation capabilities.

#### Exercise 2: Using *RViz* to *Visualise* Robot Data

We're going to place the robot in a more interesting environment now, so you'll need to make sure that you close down the Gazebo simulation that is currently running.  The best way to do this is to go to **TERMINAL 1** and enter `Ctrl+C` to close down the Gazebo processes.  It may take a bit of time, but the Gazebo window will close down after 30 seconds or so of doing this.  You should also stop your `move_square` node, if that's still running too. 

1. Return to **TERMINAL 1** and enter the following to launch a new simulation:

        [TERMINAL 1] $ roslaunch turtlebot3_gazebo turtlebot3_world.launch
    
    A new Gazebo simulation should now be launched with a Turtlebot3 Waffle in a new arena:

    <p align="center">
      <img src="figures/wk03/gazebo_tb3_world.png">
    </p>

1. In **TERMINAL 2** we then need to launch a *"Bringup"* package for the TurtleBot3, which launches a number of key processes for the robot to make it fully functional:

        [TERMINAL 2] $ roslaunch turtlebot3_bringup turtlebot3_remote.launch

    ***What does this launch file actually do?  Navigate to the `turtlebot3_bringup` package using `roscd` and locate the file that you have just executed.  See if you can work out what nodes this launch file actually executes, and what they might do.***

1. In a new terminal instance (**TERMINAL 3**), enter the following:

        [TERMINAL 3] $ rosrun rviz rviz -d `rospack find turtlebot3_description`/rviz/model.rviz
    
    A new window should now open:

    <p align="center">
      <img src="figures/wk03/rviz_tb3.png".
    </p>

    This is *RViz*, which is a ROS tool that allows us to *visualise* the data being measured by a robot in real-time.  The red dots scattered around the robot represent *laser displacement data* which is measured by the LiDAR sensor located on the top of the robot (as you discovered in [The Robot Overview](Home#tb3) Section).  This data allows the robot to *see* any obstacles in its immediate surroundings. The LiDAR sensor spins continuously, sending out laser pulses as it does so, which are reflected back to the sensor from nearby objects.  The time taken for the pulses to return can be used to determine how far away the object that reflected it is.  Because the LiDAR sensor spins and performs this process continuously, a full 360&deg; scan of the environment can be made.  In this case (because we are working in simulation here) the data represents the objects surrounding the robot in its *simulated environment*, so you should notice that the red dots produce an outline that resembles the objects in the world that is being simulated in Gazebo (or partially at least).
    
1. Next, open up a new terminal instance (**TERMINAL 4**).  Laser displacement data from the LiDAR sensor is published by the robot to the `/scan` topic. We can use the `rostopic info` command to find out more about the nodes that are publishing and subscribing to this topic, as well as the *type* of message that is being published to the `/scan` topic:

        [TERMINAL 4] $ rostopic info /scan

            Type: sensor_msgs/LaserScan

            Publishers:
             * /gazebo (http://localhost:#####/)

            Subscribers:
             * /rviz_1610979795703407300 (http://localhost:#####/) 

1. As we can see from above, `/scan` messages are of the `sensor_msgs/LaserScan` type, and we can find out more about this message type using the `rosmsg info` command:

        [TERMINAL 4]: $ rosmsg info sensor_msgs/LaserScan

            std_msgs/Header header
              uint32 seq
              time stamp
              string frame_id
            float32 angle_min
            float32 angle_max
            float32 angle_increment
            float32 time_increment
            float32 scan_time
            float32 range_min
            float32 range_max
            float32[] ranges
            float32[] intensities 

### Interpreting `/scan` (LiDAR) Data

`/scan` is a standardised ROS message that any ROS Robot can use to publish data that it obtains from a Laser Displacement Sensor such as the LiDAR on the TurtleBot3.  You can find the full definition of the `sensor_msgs/LaserScan` message [here](http://docs.ros.org/en/melodic/api/sensor_msgs/html/msg/LaserScan.html), **access the link to review the full message definition**.

`ranges` is an array of `float32` values (we know it's an array of values because of the `[]` after the data-type). This is the part of the message containing all the *actual distance measurements* that are being obtained by the LiDAR sensor (in meters).

Consider a simplified example here, taken from a TurtleBot3 robot in a much smaller, fully enclosed environment.  In this case, the displacement data from the `ranges` array is represented by green squares:

<a name="fig_lidar" />

<p align="center">
  <img src="figures/wk04/lidar_illustrated.png">
</p>

As illustrated in the figure, we can associate each data-point within the `ranges` array to an *angular position* by using the `angle_min`, `angle_max` and `angle_increment` values that are also provided within the `LaserScan` message.  We can use the `rostopic echo` command to drill down into these elements of the message specifically and find out what their values are:

<a name="echo_scan_variables" />

    $ rostopic echo /scan/angle_min -n1
    0.0
    ---

    $ rostopic echo /scan/angle_max -n1
    6.28318977356
    ---
    
    $ rostopic echo /scan/angle_increment -n1
    0.0175019223243
    ---

**Notice how we were able to access *specific variables* within the `/scan` message using `rostopic echo` rather than simply printing the whole thing?** **What does the `-n1` option do and why is it appropriate to use this here?**  **What do these values represent?** (Compare them with [the figure above](#fig_lidar)).

The `ranges` array contains 360 values in total: a distance measurement at every 1&deg; (an `angle_increment` of 0.0175 radians) around the robot. The first value in the `ranges` array (`ranges[0]`) is the distance to the nearest object directly in front of the robot (i.e. at &theta; = 0 radians, or `angle_min`). The last value in the `ranges` array (`ranges[359]`) is the distance to the nearest object at 359&deg; (i.e. &theta; = 6.283 radians, or `angle_max`) from the front of the robot. If, for example, we were to obtain the 65th value in the `ranges` array, that is: `ranges[65]`, we know that this would represent the distance to the nearest object at an angle of 65&deg; (1.138 radians) from the front of the robot (anti-clockwise).

The `LaserScan` message also contains the parameters `range_min` and `range_max`, which represent the *minimum* and *maximum* distances (in meters) that the LiDAR sensor can detect, respectively. You can use the `rostopic echo` command to report these directly too.  

**Review what we did with `rostopic echo` [above](#echo_scan_variables) to find out what these values are yourself and be aware of the limitations of the LiDAR sensor by considering these upper and lower limits.**

Finally, use the `rostopic echo` command again to display the `ranges` portion of the `LaserScan` topic message.  Don't use the `-n1` option now, so that you can see the data changing, from the terminal, in real-time, but use the `-c` option to clear the screen after every message to make things a bit clearer.  You might also need to maximise the terminal window so that you can see the full content of the array: with 360 values, the array is quite big, but is bound by square brackets `[]` to illustrate where it starts and ends, and there should be a `---` at the end of each message too, to help you confirm that you are viewing the entire thing.

The main thing you'll notice here is that there's way too much information, updating far too quickly for it to be of any real use!  As you have already seen though, it is the numbers that are flying by here that are represented by red dots in RViz.  Flick over to the RViz screen to have another look at this.  As you'll no doubt agree, this is a much more useful way to visualise the `ranges` data, and illustrates how useful RViz can be for interpreting what your robot can *see* in real-time.

What you may also notice is several `inf` values scattered around the array.  This represents sensor readings that were *greater than* the distance specified by `range_max`, so the sensor couldn't report a distance measurement in these cases. 

Stop the `rostopic echo` command from running in the terminal window by entering `Ctrl+C`.

## Simultaneous Localisation and Mapping (SLAM)

In combination, the data from the LiDAR sensor and the robot's odometry (the robot *pose* specifically) are really powerful, and allow some very useful conclusions to be made about the robot's environment.  One of the key applications of this data is *"Simultaneous Localisation and Mapping"*, or *SLAM*.  This is a tool that is built into ROS, allowing a robot to build up a map of its environment and locate itself within that map at the same time!  You will now learn how easy it is to leverage this tool in ROS.

#### Exercise 3: Building a map of an environment

1. Close down RViz by entering `Ctrl+C` in **TERMINAL 3** and also close down the *Bringup* processes running in **TERMINAL 2**, but leave the Gazebo Simulation running.

1. In **TERMINAL 2**, launch SLAM as follows:
        
        [TERMINAL 2] $ roslaunch turtlebot3_slam turtlebot3_slam.launch
        
    This will launch RViz again, and you should be able to see a model of your TurtleBot3 in a top-down view, this time with green dots representing the real-time LiDAR data. The SLAM tools will already have begun processing this data to start building a map of the boundaries that are currently visible to your robot based on its position in the environment.

1. In **TERMINAL 3** launch the `turtlebot3_telop` node and drive the robot around (you should know how to do this by now).  Re-arrange and re-size your windows so that you can see Gazebo, RViz *and* the `turtlebot3_teleop` terminal instance all at the same time! 
    
    <p align="center">
      <img src="figures/wk03/window_arrangement.png">
    </p>

1. Drive the robot around the arena slowly and perform multiple circuits to allow the SLAM processes to construct a more accurate map.
    
    <p align="center">
      <img src="figures/wk03/slam.png">
    </p>

1. Once you are happy that your robot has built a good map of its environment you can save this map using the `map_server` package.  First, stop the robot by pressing `S` in **TERMINAL 3** and then enter `Ctrl+C` to shutdown the `turtlebot3_teleop` node.
1. Then, remaining in **TERMINAL 3**, create a new directory on the Linux filesystem to store your data in:

        [TERMINAL 3] $ mkdir -p ~/myrosdata/
    
1. Then, run the `map_saver` node from the `map_server` package to save a copy of your map:

        [TERMINAL 3] $ roslaunch map_server map_saver -f ~/myrosdata/[map name]

    Replacing `[map name]` with a name of your choosing. 
    
    This will create two files: a `[map name].pgm` and a `[map name].yaml` file, both of which contain data related to the map that you have just created.  The `.pgm` file contains an *Occupancy Grid Map (OGM)*, which is used for *autonomous navigation* in ROS.  Have a look at the map by navigating to the directory where you have just saved it on the Linux filesystem (using `cd`) and launching it in an *Image Viewer Application* called *eog*:
    
        [TERMINAL 3] $ cd ~/myrosdata/
        [TERMINAL 3] $ eog [map name].pgm
    
    A new window should launch containing the map you have just created with SLAM and the `map_saver` node: 
    
    <p align="center">
      <img src="figures/wk03/slam_map.png">
    </p>
    
    White regions represent the area that your robot has determined is open space and that it can freely move within.  Black regions on the other hand represent boundaries or objects that have been detected.  Any grey area on the map represents regions that remain unexplored, or that were inaccessible to the robot.
    
1. Compare the map generated by SLAM to the real simulated environment.  **How accurately has the environment been mapped?** In a simulated environment this process should perform very well, and the map should represent the simulated environment very well (unless you didn't allow your robot to travel around and see the whole thing!)  In a real environment this is often not the case.  **Have a think about why this might be.**
1. Close the image using the `x` button on the right-hand-side of the window.

**Summary of SLAM:**

See how easy it was to map an environment in the previous exercise?  This works just as well on a real robot in a real environment too, and you will see how the same principles can be applied to a real robot later in this course. 

This illustrates the power of ROS: having access to tools such as SLAM, which are built into the ROS framework, makes it really quick and easy for a robotics engineer to start developing robotic applications on top of this. Our job was made even easier here since we used some packages that had been pre-made by the manufacturers of our TurtleBot3 Robots to help us launch SLAM with the right configurations for our exact robot.  If you were developing a robot yourself, or working with a different type of robot, then you might need to do a bit more work in setting up and tuning the SLAM tools to make it work for your own application.

The ROS Robot Programming eBook that we have mentioned previously goes into more detail on how SLAM works, and how the `turtlebot3_slam` package that we used had been configured for our robot.  You should read through Chapters 11.3 ("SLAM Application") and 11.4 ("SLAM Theory") of this book to understand a bit more about how all this works.  Pay particular attention to the following:
* What information is required for SLAM? One of these bits of information may be new to you: how does this relate to *Odometry*, which you *do* know about? (See Section 11.3.4)
* Which nodes are active in the SLAM process and what do they do?  What topics are published and what type of messages do they use?  How does the information flow between the node network?
* Which SLAM method did we use? What parameters had to be configured for our TurtleBot3 Waffle specifically, and what do all these parameters actually do?
* What are the *5 steps* in the iterative process of pose estimation? (You will see this in action in the next exercise)  

## Advanced Navigation Methods

And now for a bit of fun... 

As mentioned above, the map that you created in the previous exercise can now be used by ROS to autonomously navigate the mapped area.  We'll explore this now.

#### Exercise 4: Navigating an Environment Autonomously

1. Make sure that the only ROS process now running is the Gazebo process running in **TERMINAL 1**. Close down everything else (but leave the terminal windows open).
1. You now need to launch the `turtlebot3_navigation` package using `roslaunch`, providing the location of the map that you created in the previous exercise.  This next command is quite long, so make sure you use the whole thing to format your navigation command correctly:

        [TERMINAL 2]: $ roslaunch turtlebot3_navigation turtlebot3_navigation.launch map_file:=$HOME/myrosdata/[map_name].yaml
    
1. RViz should then open up again, this time with a top-down view of your robot and your map.
1. The robot will have been placed in the centre of the map to begin with, and an initial *pose estimation* now needs to be performed in order to locate the robot approximately in the right position:
    1. Press the "2D Pose Estimate" button at the top of the RViz screen
    1. Ignore all the real-time LiDAR data from your robot, the "heat map" and the green arrows for now, and focus on your environment map underneath. Move your cursor to the approximate point on this background map that your robot is actually positioned (refer to the Gazebo Simulation for the "real" location)
    1. Press and hold the left mouse button and a large green arrow will appear
    1. Whilst still holding down the left mouse button, rotate the green arrow to correspond to the direction that your robot is actually pointing (again, in relation to the background map)
    1. Let go of the left mouse button to set the initial robot pose and, if done correctly, the real-time LiDAR data (the green squares) should then lie more closely over the background map:
        
    <p align="center">
      <img src="figures/wk03/nav_pose_est.png">
    </p>    
    
1. We then need to move the robot around a bit to gather some more information about the environment so that the initial pose *approximation* that we made in the previous step can be iterated upon until a more accurate robot pose is determined. The cluster of small green arrows around the robot illustrates the *localisation particle cloud*, and the fact that this is so spread out at the moment indicates that there is currently a great deal of uncertainty about the actual robot pose within the environment. We therefore need to reduce the scatter in this particle cloud to reduce the uncertainty in the pose. In **TERMINAL 3** launch the `turtlebot3_telep` node again and move the robot around a bit in the simulated environment until the particle cloud in the RViz window forms a smaller cluster underneath the robot:

    <p align="center">
      <img src="figures/wk03/nav_tuned.png">
    </p>

1. Now it's time to make the robot navigate on its own!
    1. Click the "2D Nav Goal" button
    1. Move the cursor to the location on the map that you want the robot to move to
    1. Click and hold the left mouse button and a large green arrow will appear again to indicate that the *position goal* has been set
    1. Whilst still holding the left mouse button, rotate the green arrow around to set the desired *orientation goal* for the robot
    1. Release the mouse button to set the goal and your robot will then try its best to navigate to the destination autonomously
    1. Observe the robot moving on its own in the Gazebo Simulation 
1. **How did your robot get on?**  **Did it reach the goal that you set?** **If not, why do you think this didn't work?** **Try again, to see if you can improve on this.**

**Summary of Navigation:**

Once again, there is a lot more information about what you have just observed here in the ROS Robot Programming eBook. Have a read through Chapter 11.7 ("Navigation Theory") in particular, which should allow you to then answer the following:
* In the previous exercise there was a big coloured box (or "heat map") that seemed to follow our robot around... What was this and what did the colours represent?
* What is the algorithm that is used to perform pose estimation and how does it work?

## Wrapping Up

This week you have learnt how to develop an odometry-based controller to make your robot follow a square motion path.  You will likely have observed some degree of error in this which, as you already know, could be due to the fact that Odometry data is determined by dead-reckoning and is therefore subject to drift and error.  Consider how other factors may impact the accuracy on control too: ***How might the rate at which the odometry data is sampled play a role?  How quickly can your robot receive new velocity commands, and how quickly can it respond?***  Think about how this might impact the accuracy of control too.

Be aware that we did all this in simulation here too. In fact, in a real world environment, this type of navigation might be *even less effective*, since things such as measurement noise and calibration errors can also have considerable impact.  You will have the opportunity to experience this first hand later in this course.

Ultimately then, we have seen a requirement here for additional information to provide more confidence of a robot's location in its environment so as to enhance its ability to navigate effectively and avoid crashing into things!

You therefore also learnt about the LiDAR sensor today, and the information that can be obtained from it.  We explored where this data is published, how we access it, and what it tells us about a robot's immediate environment.  We then looked at some of the ways odometery and laser data can be combined to perform advanced robotic functions such as the mapping of an environment and the subsequent navigation around it.  This is all complicated stuff but, using ROS, we can leverage these tools with relative ease, which illustrates just how powerful this framework can be for developing robotic applications quickly and effectively without having to re-invent the wheel!
    
### Saving your work

Remember, the work you have done in this WSL-ROS environment today **will not be preserved** for future sessions or across different University machines automatically!  To save the work you have done here today you should now run the following script in any idle WSL-ROS Terminal Instance:

    $ rosbackup.sh

<p align="center">
  <strong>Navigating This Wiki:</strong><br />
  <a href="Week-2">&#8592; Week 2: Odometry and Basic Navigation</a> |
  <a href="Week-4">Week 4: ROS Services &#8594;</a>
</p>