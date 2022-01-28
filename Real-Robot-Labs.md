# Working with the *Real* TurtleBot3 Waffles

## Introduction

So far in this Wiki you have worked in simulation only. The material in this section however is here to help you apply your simulation-based ROS knowledge to our *Real TurtleBot3 Waffle Robots!* We start off on this page with the fundamentals: how to get started with the robots and our dedicated *Robot Laptops*, and how to get ROS up and running between the two. After that, the following pages take you through some exercises that you can have a go at to get more familiar with the hardware, to support the real-robot based assignments that you will need to complete for your course. 

*You can use these face-to-face lab sessions to have a go at implementing some of the things that you have learnt about ROS in simulation so far.*  

### Health and Safety

TODO

### Handling the Robots

TODO

## Working with the *Robot Laptops*

The WSL-ROS environment that you used throughout Weeks 1-6 of this Wiki ran **Ubuntu 20.04** and **ROS Noetic**, and the laptops (and robots) that we have in the robotics lab run exactly the same OS/Software. 

On the laptops there is a "student" user account that you should use when working in the lab. The laptop should log you into this student user account automatically on startup, but we will provide you with the account password as well, during the lab sessions, should you need it.

### Enabling *Waffle Mode*

Our robot laptops are also setup to work with [our friendly MiRo robots](https://www.miro-e.com/robot), and so there are two different modes that the laptops can operate in: *'MiRo Mode'* and *'Waffle Mode'*. Clearly, we will want to use the latter, so make sure the laptop is indeed in Waffle Mode by opening up an Ubuntu Terminal Instance on the laptop (using the `Ctrl+Alt+T` keyboard shortcut). If you see the following, then you're in *MiRo mode*:

<p align="center">
  <img width=600 src="figures/rr/miro_mode.png">
</p>

... so you'll need to switch out of this by running the follow command:

    $ robot_switch tb3

The following message indicates that the laptop has successfully been switched into *Waffle Mode*:

<p align="center">
  <img width=600 src="figures/rr/waffle_mode.png">
</p>

### Enabling *Real Robot Mode*

The robot laptops can also be used to work in simulation too (but you've probably had enough of that by now, haven't you?!). To work with the physical robots, make sure that you are in *'Real Robot Mode'* by running the following command:

    $ robot_mode robot

Once you've done both of these things, it's a good idea to **close down the terminal window.** Don’t worry if you see a pop-up message saying that "there is a process still running," just click the "Close Terminal" button to proceed. Every new terminal window you open from now on should have the correct settings applied, so you're good to go!

### WiFi

<!-- <a name="ntp" />

**Step 1:**

Connect the laptop to the *eduroam* WiFi network by clicking on the WiFi symbol in the top right-hand corner of the laptop screen and selecting *eduroam* from the list of available networks. Credentials have already been set up, so the laptop should connect straight away. Speak to a member of the teaching team if this doesn't happen.

Once connected, open up a new Terminal Instance on the laptop (using the `Ctrl+Alt+T` keyboard shortcut again). We will refer to this as **[TERMINAL 1]**. In this terminal, run the following command:

    [TERMINAL 1] $ sudo ntpdate ntp.ubuntu.com

...and enter the password for the laptop, when prompted.

We'll need to do this on the robot in a minute too and this makes sure that the time on both of the systems is synchronised, which will ensure that some of the ROS tools that we will use later can work properly. -->

<a name="dialab" />

<!-- **Step 2:** -->

The robots and Laptops will communicate with one another (and form a *ROS Network*) on a special wireless network running in the Diamond called *DIA-LAB*. Laptops must be connected to the *DIA-LAB* network in order for you to communicate with the robots, so ***make sure that this is the case now***.  DIA-LAB is an internal network, so you will not be able to access the internet and you should use the Computer Room 3 workstations to access any external resources (such as this Wiki) instead.

Credentials for *DIA-LAB* should have already been set on the laptops, allowing you to connect straight away, but speak to a member of the teaching team if you are having any issues.

If you do want to connect the laptop to the internet temporarily, then you can connect it to eduroam, but be aware that this will break any ROS network that may be running between the laptop and a robot. Credentials for eduroam have already been setup too, so you should be able to connect the laptop to this WiFi network straight away.

<a name="pairing" />

### Pairing the Laptop with a Robot

Shortly, we will launch ROS on the robot. This establishes the *ROS Master* on the robot itself, and the laptop therefore needs to know where to look to connect to the same ROS Network. Identify the number of the robot that you are working with by looking at the label printed on its body:

    dia-waffleX

The `X` indicates the *"Robot Number"* (a number between 1 and 50). To tell the laptop that this is the robot that we will be working with, run the following command:

    $ pair_with_waffle X

... replacing `X` with the actual number of the robot.

You should then see the following message:

    Pairing with robot: dia-waffleX...
    Done. Re-source the .bashrc (by typing 'src') for the changes to take effect.

Do as instructed and re-source your environment now:

    $ src

Done.

### Available IDE

*Visual Studio Code* is installed on the laptops for you to use when writing/editing your Python ROS nodes. Launch VS Code from any terminal by simply typing `code`, or you could also launch it by clicking the icon in the favourites bar on the left-hand-side of the desktop:

<p align="center" >
  <img src="figures/rr/vscode_icon.png" >
</p>

<a name="connect" />

## Getting connected

There are a number of initial steps that need to be carried out in order to start up your robot, establish communications between the robot and the laptop and get ROS running.

>**Note:** *As you will have experienced whilst working with ROS in simulation over the last six weeks: you will often need to have several terminal windows running simultaneously. Only close down terminals or shutdown processes (using `Ctrl+C`) when instructed to do so otherwise your robot may not function correctly!*

We will be accessing the robot over the DIA-LAB WiFi network via a *secure shell connection* from the laptop, allowing us to access the the Linux terminal on the robot computer. We do this using `ssh`.

***Remember to make sure the laptop is connected to the DIA-LAB WiFi network!***

1. In **[TERMINAL 1]** enter the following to establish a connection to your robot via `ssh`:

        [TERMINAL 1]: $ ssh waffle@dia-waffleY

    Replace `X` with the number of the robot that your laptop is paired with. Enter the password when requested.
1. The terminal prompt should change as follows:

        waffle@dia-waffleY:~$  

    This indicates that you are now logged in to the computer on the robot (`dia-waffleY`) via the local username: `waffle`

1. Then launch a `tmux` session to provide some advanced functionality for the remote session:

        [TERMINAL 1]: $ tmux

    Any text in the terminal should now clear and a green banner should appear across the bottom of the terminal window indicating that you are now working within a `tmux` session. [tmux](https://github.com/tmux/tmux/wiki) gives us a more robust connection to the robot and you can find a (very quick) guide for how to work with it [here](#tmux). We will refer to this terminal window as **[TERMINAL 1][TMUX 0]** for the remainder of these instructions.

1. Run the `ntpdate` command on the robot now, to make sure its system time is the same as the laptop's:

        [TERMINAL 1][TMUX 0] $ sudo ntpdate ntp.ubuntu.com

    ...enter the password for the robot when prompted.

1. To get ROS up and running we need to launch the *ROS master* on the **laptop**. Open up a new terminal window on the laptop using `Ctrl+Alt+T` (herein referred to as **[TERMINAL 2]**), and then launch `roscore`:

        [TERMINAL 2]: $ roscore

    A terminal message ending as follows:
 
        started core services [/rosout]  

    indicates that the ROS Master has been launched successfully.

1. We *then* need to launch all the core packages on the robot and we can do this using a single launch file located within a convenience package called `turtlebot3_bringup`, which is installed locally on the robot. Return to your `tmux` session in **[TERMINAL 1]** and enter the following:

        [TERMINAL 1][TMUX 0]: $ roslaunch turtlebot3_bringup turtlebot3_robot.launch

    Once you see a message containing the text:
        
        Calibration End  

    then the robot core packages are up and running.

1. To help manage all the terminal windows that are running ROS processes on the laptop, it's good to keep all of them together by using tabs within **[TERMINAL 2]**. Go to **[TERMINAL 2]** where `roscore` is running (and which will now be referred to as **[TERMINAL 2][TAB 1]**) and create a new tab using the `Ctrl+Shift+T` keyboard shortcut (we will refer to this new tab as **[TERMINAL 2][TAB 2]** from here on in).

1. Finally, we need to launch some core packages on the laptop too. This is done in the same way as on the robot using the `turtlebot3_bringup` package again (which is installed locally on the laptop as well). This time however, we will point the `roslaunch` command to a slightly different launch file. In **[TERMINAL 2][TAB 2]** enter the following:

        [TERMINAL 2][TAB 2]: $ roslaunch turtlebot3_bringup turtlebot3_remote.launch

    The following message should appear to indicate that the remote packages on the laptop have also been launched successfully:

        process[robot_state_publisher-1]: started with pid [xxxx]  

The connection between our robot and the laptop is now established, the ROS master is up and running on the laptop and a number of ROS Nodes have been launched on both the robot and laptop, so we can now start working!

## Lab Exercises

If you've not attended a face-to-face lab session before, or if you didn't finish all the exercises on your first visit, then you should move on to the ["Lab Exercises for Beginners"](Real-Robot-Lab-1) page now.

If you completed all the exercises that we set for you to try the first time then check out the ["Lab Exercises for Pros!"](Real-Robot-Lab-2) page instead.