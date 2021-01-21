# Week 3: Odometry-Based Navigation and SLAM

*You should be able to complete this week's work within the allotted 2-hour lab session.*

## Introduction

TODO...

### Intended Learning Outcomes

By the end of this week's lab session, you will be able to:
1. TODO...

## Getting Started

Launch your WSL-ROS environment by running the WSL-ROS shortcut in the Windows Start Menu (if you haven't already done so).  After a minute or two the *Windows Terminal* app should launch with an *Ubuntu terminal instance* ready to go (**TERMINAL 1**).

### Restoring your Environment

Remember that any work that you do within this WSL/Ubuntu environment will not be preserved between sessions and across different University computers.  Follow these steps to restore the work that you have done so far in these lab sessions:
1. TODO...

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
1. Navigate to the package `src` directory and locate the `move_circle.py` node.  Use the `cp` *Linux command* to create a **c**o**p**y of this file called `move_square.py`:
    
        $ cp move_circle.py move_square.py

1. Launch the newly created file in Gedit:

        $ gedit move_square.py

1. Now adapt the code to make your robot follow a **square motion path of 0.3m x 0.3m dimensions**:
    * The robot's odometry will tell you how much the robot has moved and/or rotated, and so you should use this information to achieve the desired motion path. 
    * Your Python node will therefore need to *subscribe* to the `/odom` topic as well as publishing to `/cmd_vel`.
    * If you are unsure how to approach this, have a look at a template that we have put together to help you [here](Week-3-Move-Square-Template).
1. Adapt the node further to make the robot automatically stop once it has performed two complete loops.
1. Make a launch file for this node, launch it using `roslaunch` and observe the outcome!

After following a square motion path twice, your robot should now have stopped in the same place as it started. **Is this the case, or is there a difference?**  **If you have observed any discrepancies what might be the reason(s) for these?**

## Laser Displacement Data and The LiDAR Sensor

Odometry is really important for robot navigation, but it can be subject to drift and accumulated error over time, as you may have observed in the previous exercises.  Fortunately, we have another sensor on-board our robot which provides even richer information about its environment and we can use this to supplement the odometry information to enhance its navigation capabilities.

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

1. Then, in a new terminal instance (**TERMINAL 3**), enter the following:

        [TERMINAL 3] $ rosrun rviz rviz -d `rospack find turtlebot3_description`/rviz/model.rviz
    
    A new window should now be launched:

    ![](figures/wk03/rviz_tb3.png)

    This is *RViz*, which is a ROS tool that allows us to *visualise* the data being measured by a robot in real-time.  The red dots scattered around the robot represent *laser displacement data* which is measured by the LiDAR sensor on the top of the robot (as presented in the [robot overview (TODO)]() previously).  This data allows the robot to *see* any obstacles in its immediate surroundings. The LiDAR sensor spins continuously, sending out laser pulses as it does so, which are reflected back to the sensor from nearby objects.  The time taken for the pulses to return can be used to determine how far away the object that reflected it is.  Because the LiDAR sensor spins and performs this process continuously, a full 360&deg; scan of the environment can be made.  In this case, because we are working in simulation here, the data represents the objects surrounding the robot in its *simulated environment*, so you should notice that the red dots produce an outline that resembles the objects in the world that is being simulated in Gazebo (or partially at least).
    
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

`ranges` is an array of `float32` values (we know it's an array of values because of the `[]` after the datatype). This is the part of the message containing all the *actual distance measurements* that are being obtained by the LiDAR sensor (in meters).

Consider the simplified example here, taken from a TurtleBot3 robot in a much smaller, fully enclosed environment.  In this case, the displacement data from the `ranges` array is represented by green squares:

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

The `ranges` array contains 360 values in total: a distance measurement at every 1&deg; (an `angle_increment` of 0.0175 radians) around the robot. The first value in the `ranges` array (`ranges[0]`) is the distance to the nearest object directly in front of the robot (i.e. at &theta; = 0 radians, or `angle_min`). The last value in the `ranges` array (`ranges[359]`) is the distance to the nearest object at 359&deg; (i.e. &theta; = 6.283 radians, or `angle_max`) from the front of the robot. If, for example, we were to obtain the 65th value in the `ranges` array, that is: `ranges[65]`, we know that this would represent the distance to the nearest object at 65&deg; (1.138 radians) from the front of the robot (anti-clockwise).

The `LaserScan` message also contains the parameters `range_min` and `range_max`, which represent the *minimum* and *maximum* distances (in meters) that the LiDAR sensor can detect, respectively. You can use the `rostopic echo` command to report these directly too.  

**Review what we just did [above](#echo_scan_variables) to find out what these values are yourself and be aware of the limitations of the LiDAR sensor by considering these upper and lower limits.**

Finally, use the `rostopic echo` command again to display the `ranges` portion of the `LaserScan` topic message.  Don't use the `-n1` option now, so that you can see the data changing, from the terminal, in real-time, but use the `-c` option to clear the screen after every message to make things a bit clearer.  You might also need to maximise the terminal window so that you can see the full content of the array: with 360 values, the array is quite big, but is bound by square brackets `[]` to illustrate where it starts and ends, and there shoudl be a `---` at the end of each message too, to help you confirm that you are viewing the entire thing.

The main thing you'll notice here is that there's too much information, updating far too quickly for it to be of any real use!  As you have already seen though, it is the numbers that are flying by here that are represented by red dots in RViz.  Flick over to the RViz screen to have another look at this.  As you'll no doubt agree, this is a much more useful way to visualise the `ranges` data, and illustrates how useful RViz can be for interpreting what your robot can *see* in real-time.

What you may also notice is several `inf` values scattered around the array.  This represents sensor readings that were *greater than* the distance specified by `range_max`, so the sensor couldn't report a distance measurement in these cases. 

Stop the `rostopic echo` command from running in the terminal window by entering `Ctrl+C`.

## Simultaneous Localisation and Mapping (SLAM)

In combination, the data from the LiDAR sensor and the robot's odometry (the robot *pose* specifically) are really powerful, and allow some very useful conclusions to be made about the robot's environment.  One of the key applications of this data is *"Simultaneous Localisation and Mapping"*, or *SLAM*.  This is a tool that is built into ROS, allowing a robot to build up a map of its environment and locate itself within that map at the same time!  You will now learn how easy it is to leverage this tool in ROS.

#### Exercise 3: Building a map of an environment

1. Close down RViz by entering `Ctrl+C` in **TERMINAL 3** and also close down the *Bringup* processes running in **TERMINAL 2**, but leave the Gazebo Simulation running.

1. In **TERMINAL 2**, launch SLAM as follows:
        
        [TERMINAL 2] $ roslaunch turtlebot3_slam turtlebot3_slam.launch
        
    This will launch RViz again, and you should be able to see a model of your TurtleBot3 in a top-down view, this time with green dots representing the real-time LiDAR data. The SLAM tools will already have begun processing this data to start building a map of the boundaries that are currently visible to your robot based on its position in the environment.

1. In **TERMINAL 3** launch the `turtlebot3_telop` node and drive the robot around (you should know to do this by now).  You may need to rearrange all your windows so that you can see Gazebo, RViz *and* the terminal instance with the `turtlebot3_teleop` node running at the same time! 

    > **Note:** *To build an accurate map it's best to drive around slowly and perform multiple circuits of the whole area.*

1. Once you are happy that your robot has built a good map of its environment, you can save this map using the `map_server` package.  First, create a new directory on the Linux filesystem to store your data in, you can do this in **[TERMINAL 4]**, which should currently be inactive:

        [TERMINAL 4] $ mkdir -p ~/rosdata
    
1. Then, use `rosrun` to run the `map_saver` node from the `map_server` package to save a copy of your map:

        [TERMINAL 4] $ rosrun map_server map_saver -f ~/rosdata/[map name]

    Replacing `[map name]` with a name of your choosing. 
    
    This will create two files: a `[map name].pgm` and a `[map name].yaml` file, both of which contain data related to the map that you have just created.  The `.pgm` file contains an *Occupancy Grid Map (OGM)*, which is used for *autonomous navigation* in ROS.  Have a look at the map by navigating to the directory where you have just saved it on the Linux filesystem (using `cd`) and launching the Windows File Explorer from here:
    
        [TERMINAL 4] $ cd ~/rosdata
        [TERMINAL 4] $ explorer.exe .
    
    You should be able to view the file by double clicking it (CHECK).  Here, white regions represent the area that your robot has determined is open space and that it can freely move within.  Black regions on the other hand represent boundaries or objects that have been detected.  Any grey area on the map represents regions that remain unexplored, or that were inaccessible to the robot.
    
1. Compare the map generated by SLAM to the real simulated environment.  **How accurately has the environment been mapped?** 
    
[TUNING, OPTIMISATION, FURTHER READING]    

## Advanced Navigation Methods

And now for a bit of fun...

#### Exercise 4: Navigating an Environment Autonomously


## Wrapping Up


    
### Saving your work

Remember, the work you have done in the WSL/Ubuntu session today **will not be preserved** for future sessions and across different University machines automatically!  You need to export your environment to your University U: Drive now, so that you can restore it again for future lab sessions.  To do this... (TODO)

<p align="center">
  <strong>Navigating This Wiki:</strong><br />
  <a href="Week-2">&#8592; Week 2: Odometry and Basic Navigation</a> |
  <a href="Week-4">Week 4: ROS Services &#8594;</a>
</p>