# Week 1: ROS and Linux Basics

*You should be able to complete this week's work within the allotted 2-hour lab session.*

## Introduction

In this first week you will learn the basics of ROS and become familiar with some of the key tools and principles of this framework, allowing you to programme robots and work with ROS applications effectively.  For the most part, you will interact with ROS using the *Linux command line* and so you will also become familiar with some key Linux command line functions that will help you.  Finally, you will learn how to programme some basic ROS Nodes using Python.

### Intended Learning Outcomes

By the end of this week's lab session, you will be able to:
1. Control a TurtleBot3 Robot, in simulation, using ROS
1. Launch ROS applications using `roslaunch` and `rosrun`
1. Interrogate running ROS applications using key ROS command line tools
1. Build a ROS package containing multiple nodes, and programme these nodes (in Python) to communicate with one another using ROS Communication Methods
1. Navigate a Linux filesystem and learn how to do various filesystem operations from within a Linux Terminal 

## Packages

ROS applications are organised in *packages*.  ROS packages are collections of scripts, parameters and configurations relating to some common robot functionality, and ROS uses packages as a way to organise all the programs running on a robot.  **The package system is a fundamental concept of ROS, and all ROS programs are organised in this way**. 

1. If you haven't done so already, launch your WSL-ROS environment by running the WSL-ROS shortcut in the Windows Start Menu.  This should open up a *terminal application* and an *Ubuntu terminal instance*.  We'll refer to this terminal instance as **TERMINAL 1**
1. In the terminal enter the following command to launch a simulation of a TurtleBot3 Waffle in an empty world:  
        
        [TERMINAL 1] $ roslaunch turtlebot3_gazebo turtlebot3_empty_world.launch
    
    > **Note:** *A `$` symbol indicates a command that should be entered directly into a Linux Terminal.  Enter (or copy and paste) all the text after the `$` into the terminal, excluding the `$` itself!* 
 
1. A Gazebo simulation window should open and within this you should see a TurtleBot3 Waffle (similar to the real robots that you will be working with later this semester) in empty space:

    ![A Gazebo Simulation of a TurtleBot3 Waffle in an empty world](figures/common/gazebo_tb3_emptyworld.png)

<a name="teleop" />

#### Exercise 1: Making the robot move

1. With your Gazebo Simulation up and running, return to the terminal application and open up a new Ubuntu terminal window (**TERMINAL 2**) by pressing the *New Tab* button: 

    ![](figures/wk01/wt_new_tab.png)
    
    or pressing the `Ctrl+Shift+T` keyboard shortcut.  In the new terminal instance enter the following command:
        
        [TERMINAL 2] $ roslaunch turtlebot3_teleop turtlebot3_teleop_key.launch

1. Follow the instructions provided in the terminal to drive the robot around in its simulated environment

**Summary:** 

You have so far launched two separate ROS applications using the `roslaunch` command.  `roslaunch` is one way to launch ROS programs.  As you should have observed from the above examples, we use this command in the following way:

    roslaunch [package name] [launch file]
The command takes two parameters as inputs: `[package name]` is the name of the *ROS package* containing the functionality that we want to execute and `[launch file]` is a file within that package that tells ROS exactly what functionality within the package we want to launch.

#### Exercise 2: Exploring a Package

`roscd` is a *ROS command* that allows us to navigate to the directory of any ROS package installed on our system, without us needing to know the path to the package beforehand.

1. Open up a new terminal instance (**TERMINAL 3**) and use the `roscd` command to navigate to the `turtlebot3_teleop` package directory on our Linux filesystem:
  
        [TERMINAL 3] $ roscd turtlebot3_teleop

    The terminal prompt should have changed to illustrate where on the filesystem the `roscd` command has just taken you:
    ![](figures/wk01/tb3_teleop_dir.png)
    
    [ADD ANNOTATIONS TO FIGURE]

1. `pwd` is a *Linux command* which tells us where the terminal is currently located in the filesystem (i.e. **P**rint **W**orking **D**irectory).  Use this to confirm what the terminal prompt is telling you:

        [TERMINAL 3] $ pwd
    
    We now know *where* the `turtlebot3_teleop` package is located on our machine, and we can then use more Linux commands to explore this further:
1. `ls` is a Linux command which **lists** the contents of the current working directory.  Use this to list the contents of the `turtlebot3_teleop` package directory.

        [TERMINAL 3] $ ls
    
    In the output of this command, [items printed in blue will be folders (aka "directories") and items printed in white will be files (files will typically have a file extension too)(AMEND)].  **How many items are there in the `turtlebot3_teleop` package directory?  How many of these are folders, and how many are files?**  
    
    *Launch files* for a package are typically located in a *launch* folder within the package directory.  You should have noticed a launch folder in the output from `ls` in the previous step.
1. `cd` is a *Linux command* that allows us to **C**hange the **D**irectory that the terminal is currently located in.  Use this to navigate to the `turtlebot3_teleop` package launch folder and then use `ls` again to see what's in there. 
    In this folder you should see the `turtlebot3_teleop_key.launch` file that we executed with the `roslaunch` command in Exercise 1.  We will now have a look at the contents of this file...
1. `cat` is a *Linux command* that we can use to display the contents of a file in the terminal.  Use this to display the contents of the `turtlebot3_teleop_key.launch` file.

        [TERMINAL 3] $ cat turtlebot3_teleop_key.launch

**Summary:**

From the output of `cat` in the step above you should have noticed that the contents of a launch file are contained within a `<launch>` tag:
    
    <launch>
    ... 
    </launch>
    
Within that, we also have (amongst other things) a <node> tag which tells ROS exactly what scripts or executables to launch, and how to launch them:
    
    <node pkg="turtlebot3_teleop" type="turtlebot3_teleop_key" name="turtlebot3_teleop_keyboard"  output="screen">
    </node>
    
The attributes here have the following meaning:
* __pkg__: The name of the *ROS package* containing the functionality that we want to launch
* __type__: The name of the script (or *Node*) that we want to execute within that package
* __name__: A descriptive name that we want to give to the ROS node
* __output__: The place where any output from the node will be printed (either *screen* where the output will be printed to our terminal window, or *log* where the output will be printed to a log file)

*ROS Nodes* are executable programs that perform specific robot tasks and operations, such as remote (or "teleoperational") control, as we have seen in the above example. 

The `turtlebot3_teleop` package that we have just interrogated here is a package that has been installed on our Linux machine, so the package contents that we have just viewed are fairly minimal, and the Nodes (the source code files) are actually located elsewhere on the system.  In fact, the `turtlebot3_teleop_key` node is actually located in the `/opt/ros/melodic/lib/` directory and **you could use the Linux/ROS command line tools that you have learnt about above to interrogate this file, if you wanted to...**.

When we create our own packages and nodes these will be located in the package directory (unlike the *installed* package above).  We will learn more about this in a later exercise. 

A ROS Robot may have hundreds of individual nodes running simultaneously to carry out all its necessary operations and actions. Each node runs independently, but uses *ROS communication methods* to communicate and share data with other nodes on the system.

## Publishers and Subscribers: A *ROS Communication Method* 

You can use the *ROS command* `rosnode` to view all the nodes that are currently active on a ROS system.

You should currently have three terminal windows active: the first in which you launched the Gazebo simulation (**TERMINAL 1**), the second with your `turtlebot3_teleop_keyboard` node active (**TERMINAL 2**), and the third where you explored the contents of the `turtlebot3_teleop` package directory (**TERMINAL 3**), which should now be idle.

#### Exercise 3: Visualising the ROS Network

1. In **TERMINAL 3** enter `$ cd ~` to go back to your home directory (aka: `~`)
1. Use the following command to have a look at what nodes are currently active:

        [TERMINAL 3] $ rosnode list

    Only a handful of nodes should be listed:

        /gazebo
        /gazebo_gui
        /rosout
        /turtlebot3_teleop_keyboard

1. We can visualise the connections between the active nodes by using the `rqt_graph` node within the `rqt_graph` package. We can use `rosrun` to launch this node directly (you might get some error messages, but don't worry about them):

        [TERMINAL 3] $ rosrun rqt_graph rqt_graph

    A new window should then open, displaying something similar to the following (hover over the diagram to enable colour highlighting):

    ![A visualisation of all the ROS nodes active on the system and the flow of information between them](figures/wk01/rqt_graph.png)

    This tool shows us that the `/turtlebot3_teleop_keyboard` and `/gazebo` nodes are communicating with one another.  The direction of the arrow tells us that the `/turtlebot3_teleop_keyboard` node is a *Publisher* and the `/gazebo` node is a *Subscriber*. The two nodes communicate via a *ROS Topic*, in this case the `/cmd_vel` topic, and on this topic the `/turtlebot3_teleop_keyboard` node publishes *messages*.

#### Exercise 4: Exploring ROS Topics and Messages

We can find out more about the `/cmd_vel` topic by using the `rostopic` *ROS command*.

1. In a new terminal instance (**TERMINAL 4**) type the following:

        [TERMINAL 4] $ rostopic info /cmd_vel

    This should provide an output similar to the following:
    
        Type: geometry_msgs/Twist

        Publishers:
         * /turtlebot3_teleop_keyboard (http://localhost:55047/)

        Subscribers:
         * /gazebo (http://localhost:54509/)
 
    This confirms what we discovered earlier about the publisher(s) and subscriber(s) to the `/cmd_vel` topic.  In addition, this also tells us the *topic type*, or the *type of message* that is being published on this topic.

    <a name="rosmsg" />

1. We can use the *ROS command* `rosmsg` to provide further information about this message, or any other message that we may be interested in:

        [TERMINAL 4] $ rosmsg show geometry_msgs/Twist

    From this, we should obtain the following:

        geometry_msgs/Vector3 linear
          float64 x
          float64 y
          float64 z
        geometry_msgs/Vector3 angular
          float64 x
          float64 y
          float64 z

    We'll learn more about what this means [next week](Week-2).

1. To finish, shut down any active terminal processes by entering `Ctrl+C` in any that still have processes running (Terminals 1, 2 and 3).  The associated Gazebo and rqtgraph windows should close as a result of this too.

<a name="ex_catkin_create_pkg" />

#### Exercise 5: Creating a Package

As we learnt earlier, ROS programs (Nodes) need to be contained within packages, and so we need to create a package in order to start creating ROS nodes. In the following exercises we will create some simple publisher and subscriber nodes in Python and send messages between them.

ROS provides a tool to create a new ROS package and ensure that all the essential elements are present: `catkin_create_pkg`.

It is important to work in a specific file system location when we create and work on our own ROS packages, so that ROS can access and build everything appropriately.  These spaces are called *"Catkin Workspaces"*, and one has been created for you to work in for these labs, called `catkin_ws`.

1. We can navigate to the `catkin_ws` folder by using the Linux `cd` command. In **TERMINAL 1** enter the following:

        [TERMINAL 1] $ cd ~/catkin_ws/

1. Inside the catkin workspace there is a directory called `src` (use the `ls` command to confirm this). All new packages need to be located in the `src` folder, so we need to be here when we use the `catkin_create_pkg` tool to create a new package. So, use the `cd` command again to navigate to the `catkin_ws/src` folder:

        [TERMINAL 1] $ cd src

1. Now, use the `catkin_create_pkg` script to create a new package called `pubsub_example` which will have `std_msgs` and `rospy` as dependencies:

        [TERMINAL 1] $ catkin_create_pkg pubsub_example std_msgs rospy

    **What did the `catkin_create_pkg` tool just do?**  (Hint: there are four things, and it will have told you!)

1. Navigate into this new package directory and use `ls` to list the content that has been created by the `catkin_create_pkg` tool.

Catkin packages are typically organised in the following way, and have a few essential features that **must** be present in order for the package to be valid.  These items are highlighted with [*]:

    package_folder/      -- All packages must be self-contained within their own root folder [*]
      |-launch/          -- A folder for launch files
      |-src/             -- A folder for source files (python scripts etc)
      |-CMakeLists.txt   -- Rules for compiling the package [*]
      `-package.xml      -- Information about the package [*]

You will have noticed that the `catkin_create_pkg` tool made sure that the essential features of a Catkin Package were created, when you asked it to build your `pubsub_example` package.

#### Exercise 6: Creating a Publisher node

1. Within the `pubsub_example` package directory, navigate to the `src` folder using the `cd` command
1. `touch` is a *Linux command* that we can use to create an empty file.  Use this to create an empty file called `publisher.py`, which we will add content to shortly:

        [TERMINAL 1] $ touch publisher.py

    <a name="chmod" />

1. Because we want to execute this script eventually, we will need to give the file execute permissions, which may not have been set by default when the file was created in the previous step. To do this, we can use the Linux `chmod` command in the following way: `chmod +x [name of the python script]`. Make sure you do this for the file you created in the step above:

        [TERMINAL 1] $ chmod +x publisher.py

1. We can now open this file in a text editor. In this case, we will use *gedit*.  We can launch this from the command line and tell it to open the empty `publisher.py` file that we have just created:

        [TERMINAL 1] $ gedit publisher.py

1. Once opened, copy the code provided [here](Week-1-Publisher-Node) into the empty file, save it and close gedit.
    **Note:** *It is important that you understand how this code works, so you should have a look at the [explainer](Week-1-Publisher-Node#explainer), provided below the code.*
    
1. We can now run this node using the *ROS command* `rosrun`. However, we closed everything down earlier on, so the `ROS Master` is no longer active.  First then, we need to re-launch it manually using `roscore`:

        [TERMINAL 1] $ roscore
        
1. Then, in **TERMINAL 2**, use `rosrun` to execute the `publisher.py` script that you have just created by providing the relevant information to the `rosrun` command as follows: `rosrun [package name] [script name]`
    If you see a message in the terminal similar to the following then the node has been launched successfully:
        
        publisher node is active...

    We can further verify that our publisher node is running using a number of different tools. Try the following in **TERMINAL 3**:

1. `$ rosnode list`: This will provide a list of all the nodes that are currently active on the system. Verify that the `/publisher_node` is visible in this list.
1. `$ rostopic list:` This will provide a list of the topics that are currently being used by nodes on the system. Verify that the `/chatter` topic is present within this list.

<a name="rostopic" />

### Using the rostopic command

So far we have used the `rostopic` ROS command with two additional arguments:

* `list` to provide us with a *list* of all the topics that are active on our ROS system, and
* `info` to provide us with *information* on a particular topic of interest.

<a name="autocomplete" />

We can use the *autocomplete* functionality of the Linux terminal to provide us with a list of *all* the available options that we can use with the `rostopic` command.  To do this you can type `rostopic` followed by a space and then press the `Tab` key twice (note, this will not work if you copy and paste):

        rostopic[SPACE][TAB][TAB]

You should then be presented with a list of the available arguments for the `rostopic` command:
![An illustration of the autocomplete functionality of the Linux terminal as applied to the rostopic command](figures/wk01/rostopic_autocomplete.png)
    
* `rostopic hz [topic_name]` provides information on the frequency (in Hz) at which messages are being published to a topic:

        [TERMINAL 3] $ rostopic hz /chatter

    This should tell us that our publisher node is publishing messages to the `/chatter` topic at (or close to) 10 Hz, which is exactly what we ask for in the `publisher.py` file (in the `__init__` part of our `Publisher` class). Press `Ctrl+C` to stop this command.

* `rostopic echo [topic_name]` shows the messages being published to a topic:

        [TERMINAL 3] $ rostopic echo /chatter

    This will provide a live stream of the messages that our `publisher.py` node is publishing to the `/chatter` topic. Press `Ctrl+C` to stop this.

* We can see some additional options for this command by viewing the help documentation:

        [TERMINAL 3] $ rostopic echo -h

    From here, for instance, we can learn that if we just wanted the echo command to display a set number of messages from the `/chatter` topic we could use the `-n` option. To display the most recent two message only for example:

        [TERMINAL 3] $ rostopic echo /chatter -n2

#### Exercise 7: Creating a Subscriber Node

You will now create another node to *subscribe* to the `/chatter` topic and access the information that our publisher node is outputting.

1. In **TERMINAL 3** use the filesystem commands that were introduced earlier (`cd`, `ls` and `roscd`) to navigate to the `src` folder of the `pubsub_example` package that we created earlier.
1. Use the same procedure as before to create a new empty Python file called `subscriber.py` and make it executable.
1. Then, open the newly created `subscriber.py` file in `gedit`, paste in the code provided [here](Week-1-Subscriber-Node), save the file and close gedit again.  *Once again, it's important that you understand how this code works, so we have provided an [explainer](Week-1-Subscriber-Node#explainer) for this too.*

1. Use `rosrun` (remember: `rosrun [package name] [script name]`) to run your newly created `subscriber.py` node. If your publisher and subscriber nodes are working correctly you should see an output similar to the following:
    ![](figures/wk01/subscriber_output.png)

1. As before, we can find out what nodes are running on our system by using the `$ rosnode list` command. Open a new terminal window (**TERMINAL 4**), run this and see if you can identify the nodes that you have just launched.

1. Finally, close down your publisher and subscriber nodes and the ROS Master by entering `Ctrl+C` in Terminals 1, 2 and 3.

## Launch Files

At the beginning of this lab session we launched our Gazebo Simulation and the `turtlebot3_teleop_keyboard` node using *launch files* and the `roslaunch` command. This provides a means to launch multiple ROS nodes simultaneously, and we will demonstrate this by building a launch file for the publisher and subscriber nodes that we have just created.

<a name="ex_launch_file" />

#### Exercise 8: Creating a launch file

1. In **TERMINAL 1**, use `roscd` to navigate to the `pubsub_example` package directory.
1. Use the Linux `mkdir` command to **m**a**k**e a new **dir**ectory in the package root folder called `launch`:

        [TERMINAL 1] $ mkdir launch

1. Use the `cd` command to enter the launch folder that you have just created, then use the `touch` command (in the same way as before) to create a new, empty file called `pub_sub.launch`.
1. Open this launch file in gedit and enter the following text:

        <launch>
          <node pkg="pubsub_example" type="publisher.py" name="pub_node"  output="screen">
          </node>
        </launch>

1. This is only partially complete.  The content that you have just added to the launch file will launch the publisher node, but not the subscriber.  Add another `<node>` tag to launch the subscriber node as well.
1. Once you have done this, save the file and close gedit.
1. The publisher and subscriber nodes *and* `roscore` can now be launched with a single `roslaunch` command. Issue a correctly formatted command in **TERMINAL 1**, using `roslaunch` to do this (remember: `roslaunch [package name] [launch file]`)
1. In **TERMINAL 2** use `$ rosnode list` to check if your publisher and subscriber nodes have both been launched successfully.

**Summary:**

* `roslaunch` can be used to launch multiple nodes on a robot using *one single command*.
* `roslaunch` will automatically launch the ROS Master (via `roscore`) if it isn't already running.  **Did you notice that we didn't have to do this manually in the previous exercise, but we did when we launched our nodes individually using `rosrun`?**
* In the `rospy.init(...)` functions of our `publisher.py` and `subscriber.py` Python scripts, we defined a node name and set `anonymous=True`. As a result, when we launched our nodes manually using `rosrun`, the names we defined were honoured, but were appended with a unique combination of numbers.
* When we launched our nodes using `roslaunch` however, the node names were set according to what we had defined in the `name` field of the `<node>` tag within the launch file, and anything specified within the `rospy.init(...)` function within our Python scripts was overwritten as a result.

## Wrapping Up

In this session we've learnt about some of the key principals of ROS, such as: Packages; Launch files; Nodes; and the Publisher-Subscriber Communication method using Topics and Messages.

We have learnt how to use some key ROS commands:
* `roslaunch`: launch multiple ROS Nodes via launch files
* `roscd`: navigate the ROS filesystem using a package name alone
* `rosnode`: display information about ROS Nodes
* `rosrun`: run executables within a ROS package
* `rostopic`: Display information about active ROS topics
* `rosmsg`: Display information about ROS messages
* `catkin_create_pkg`: A script for creating ROS package templates
* `roscore`: A script to launch the *ROS Master*: The baseline nodes and programs that are required for ROS to function

We have also learnt how to work in the Linux Terminal and navigate a Linux filesystem using key commands such as:
* `pwd`: Prints the path of the current working directory to show you which directory you're currently located in
* `ls`: Lists the files in the current directory
* `cd`: Change directory to move around the file system
* `mkdir`: Make a new directory (`mkdir [new_folder]`)
* `cat`: Show the contents of a file
* `chmod`: Modify file permissions (i.e. to add execute permissions to a file for all users: `chmod +x [file]`)
* `touch`: Create a file without any content

Finally, we have learnt how to create basic ROS nodes in Python to both publish and subscribe to ROS topics using standard ROS messages.

### Saving your work

Remember, the work you have done in the WSL/Ubuntu session today **will not be preserved** for future sessions and across different University machines automatically!  You need to export your environment to your University U: Drive now, so that you can restore it again for future lab sessions.  To do this... (TODO)

<p align="center">
  <strong>Navigating This Wiki:</strong><br />
  <a href="Getting-Started">&#8592; Getting Started</a> |
  <a href="Week-2">Week 2: Odometry and Basic Navigation &#8594;</a>
</p>