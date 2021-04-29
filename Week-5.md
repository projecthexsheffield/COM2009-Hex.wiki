# ROS Actions

*You should be able to complete **most** of this week's work within the allotted 2-hour lab session, but you may wish to spend a bit more time on the final two exercises.*
<!--
> **Note:** *There are **two** intentional errors planted in this week's lab material!  Can you find them and work out how to fix them?!*
-->
## Introduction

This week you will learn about a third (and final) communication method available within ROS: *Actions*.  Actions are essentially an enhanced version of ROS Services, and you will learn about exactly how these two differ and why you might choose to employ an action over a service for a robotic application. 

### Intended Learning Outcomes

By the end of this week's lab session, you will be able to:
1. Recognise how ROS Actions differ from Services and explain where this method might be useful in robot applications.
1. Explain the structure of Action messages and identify the relevant information from them, enabling you to build Action Servers and Clients which harness them.
1. Implement Python Action *Client* nodes that utilise concurrency and preemption.
1. Develop Action Server & Client nodes, utilising custom action messages, to invoke a robotic search strategy.

## Getting Started

Launch your WSL-ROS environment by running the WSL-ROS shortcut in the Windows Start Menu.  Remember to restore your work from last week by running the restore script in the Ubuntu terminal instance that should now be active (**TERMINAL 1**):

    [TERMINAL 1] $ rosrestore.sh

### Downloading the Week 5 Package

We're not going to launch a simulation just yet this week.  Firstly, you'll need to download and compile an additional ROS package that we have put together for this week's lab. 

1. To do this, first make sure that you are located in your home directory:

        [TERMINAL 1] $ cd ~

1. Then, download the `week5.sh` build file:

        [TERMINAL 1] $ wget https://raw.githubusercontent.com/tom-howard/com2009_actions/master/build/week5.sh

1. Make this file executable using `chmod` and then run it:
    1. `[TERMINAL 1] $ chmod +x week5.sh`
    2. `[TERMINAL 1] $ ./week5.sh`

1. Give this a bit of time to compile and, once it's done, verify that you can see the *custom action messages* that we have created for this week's lab session by running:

        [TERMINAL 1] $ rosmsg list | grep com2009_actions/Camera
    
    Which should provide the following list of action messages that have been compiled from the package:

        com2009_actions/CameraSweepAction
        com2009_actions/CameraSweepActionFeedback
        com2009_actions/CameraSweepActionGoal
        com2009_actions/CameraSweepActionResult
        com2009_actions/CameraSweepFeedback
        com2009_actions/CameraSweepGoal
        com2009_actions/CameraSweepResult

## Calling an Action Server

Before we talk about what actions actually are, we're going to dive straight in and see one in *action* (no pun intended).  Before you do this though, you'll need to create an additional folder in your home directory, which we'll use to store some images:

    [TERMINAL 1] $ mkdir -p ~/myrosdata/week5_images

#### Exercise 1: Launching an Action Server and Calling it from the Command Line

We'll play a little game here.  We're going to launch our TurtleBot3 Waffle in a *mystery environment* now, and we're going to do this by launching gazebo *headless* i.e. Gazebo will be running behind the scenes, but there'll be no Graphical User Interface (GUI) to show us what the environment actually looks like.  Then, we'll use an *action server* to make our robot scan the environment and take pictures for us, to reveal its surroundings!

1. To launch our TurtleBot3 Waffle in the mystery environment, use the following `roslaunch` command:

        [TERMINAL 1] $ roslaunch com2009_actions headless_turtlebot3.launch

    Messages in the terminal should indicate that ROS and the Gazebo simulation have been launched, but that's about it!

1. Next, *open up a new instance of the Windows Terminal Application*.  To do this click the Windows Start Menu button, start typing "Windows Terminal" and click the app shortcut that should appear (we'll call this **WT(B)**):
    <p align="center">
      <img src="figures/wk05/win_menu_wt.png">
    </p>
1. In **WT(B)** have a look at all the topics that are currently active on the ROS network (you should know exactly how to do this by now!)

    <a name="action_launch" />

1. Return to the original Windows Terminal instance (the one with the Gazebo processes running, and which we'll now refer to as **WT(A)**), open up a new tab (**WT(A) TERMINAL 2**) and launch an action server that we have already prepared for you for this exercise:

        [WT(A) TERMINAL 2] $ roslaunch com2009_actions camera_sweep.launch

1. Now, return to **WT(B)** and take a look again at all the topics that are active on the ROS network.  **What do you notice?  Anything new there now compared to when you ran the same command before?**
    
    <a name="action_msgs" />
    
    You should in fact notice 5 new items in that list:

        /camera_sweep_action_server/cancel
        /camera_sweep_action_server/feedback
        /camera_sweep_action_server/goal
        /camera_sweep_action_server/result
        /camera_sweep_action_server/status

    A ROS action therefore has *five* messages associated with it.  We'll talk about these in a bit more detail later on, but for now, all we need to know is that in order to *call* an action, we need to send the action server a ***Goal***.

1. ROS Actions use *topic messages*, so we can tap into the ROS network and observe the messages being published to these in exactly the same way as we have done in previous weeks using `rostopic echo`.  In order to monitor some of these messages now, we'll launch a couple more instances of the Windows Terminal, so that we can view a few things simultaneously:
    1. Once again, launch an additional Windows Terminal instance by clicking the Windows Start Menu button, typing "Windows Terminal" and clicking the app shortcut that should appear (this one will be called **WT(C)**):
    1. Do this *again* to launch *another Windows Terminal instance*, which we'll call **WT(D)**
    1. You should now have *four* Windows Terminal applications open! Arrange these so that they are all visible: 
        <p align="center">
          <img src="figures/wk05/four_win_terms.png">
        </p>

1. In **WT(C)** run a `rostopic echo` command to *echo* the messages being published to the `/camera_sweep_action_server/feedback` topic:

        [WT(C)] $ rostopic echo /camera_sweep_action_server/feedback

    To begin with, you will see the message:

        WARNING: no messages received and simulated time is active.
        Is /clock being published?

    Don't worry about this.

1. Do the same in **WT(D)**, but this time to echo the messages being published to the `/result` part of the action server message.
1. Now, going back to **WT(B)**, run the `rostopic pub` command on the `/camera_sweep_action_server/goal` topic, using the autocomplete functionality of the Linux command line to help you format the message correctly by entering:

        [WT(B)] rostopic pub /camera_sweep_action_server/goal[SPACE][TAB][TAB]

    This should provide you with the following:

        $ rostopic pub /camera_sweep_action_server/goal com2009_actions/CameraSweepActionGoal "header:
          seq: 0
          stamp:
            secs: 0
            nsecs: 0
          frame_id: ''
        goal_id:
          stamp:
            secs: 0
            nsecs: 0
          id: ''
        goal:
          sweep_angle: 0.0
          image_count: 0"

1. Edit the `Goal` portion of the message by modifying the `sweep_angle` and `image_count` parameters:
    * **sweep_angle** is the angle (in degrees) that the robot will rotate on the spot
    * **image_count** is the number of images it will capture from its front-facing camera while it is rotating
1. Once you have decided on some values, hit `Enter` to actually publish the message and *call* the action server.
    ***Keep an eye on all four terminal instances.  What do you notice happening in each of them?***
1. Now, in **WT(B)**:
    1. Cancel the `rostopic pub` command by entering `Ctrl+C`
    1. Navigate to the image directory that we created earlier:
            
            [WT(B)] $ cd ~/myrosdata/week5_images
            
    1. Have a look at the contents of the directory using `ll` (a handy alias for the `ls` command):
    
            [WT(B)] $ ll
            
        You should see the same number of image files in there as you requested with the `image_count` parameter.
    
    1. Launch `eog` in this directory and click through all the images to reveal your robot's *mystery environment*:

            [WT(B)] $ eog .

1. To finish off, open another tab in the **WT(A)** terminal instance (**WT(A) TERMINAL 3**) and launch the *Gazebo client* to view the simulation that has, until now, been running headless:

        [WT(A) TERMINAL 3] $ gzclient

1. The actual simulated environment should now be revealed!!  To finish off, close down all the active processes (of which there are now many!):
    1. Close down the `eog` window and close the **WT(B)** Windows Terminal instance.
    1. Stop the `rostopic echo` commands that are running in **WT(C)** and **WT(D)** by entering `Ctrl+C` in each of them and then close each of the Windows Terminal instances.
    1. Then, enter `Ctrl+C` in **WT(A) TERMINAL 3**, **2** and **1** to stop the Gazebo GUI, the Action Server *and* the Gazebo simulation processes respectively, but leave all the tabs in **WT(A)** open.

**Summary:**

Phew, that was a long one!  Essentially what we have done here is launched an action server and then called it from the command line using `rostopic pub`.  Hopefully, while the action server was performing the task that we had requested, you also noticed that it was providing us with some *real-time feedback* on how it was getting on (in **WT(C)**).  In the same way as a ROS Service, it should also have provided us with a *result* (in **WT(D)**), once the action had been completed.  *Feedback* is one of the key features that differentiates a ROS Action from a ROS Service, but there are other interesting features too, and we'll explore these in more detail now.

## What is a ROS Action?

As you will have observed from the above exercise, a ROS Action actually seems to work a lot like a ROS Service.  We've seen that we have a ***feedback*** message associated with an Action though, which is indeed different, but this isn't the main differentiating feature.  The key difference is that the node that calls a ROS Action (an action *"Caller"* or *"Client"*) *doesn't* need to wait until the action is complete before it can move on to something else: it can continue to do other tasks at the same time.  Unlike ROS Services then, ROS Actions are *Asynchronous*, which makes them useful when implementing robotic behaviours that take a longer time to execute, and which an Action *Client* might need to be updated on throughout the process.

Recall the [five messages associated with the action server in the exercise above](#action_msgs), the messages had the following names:

    /cancel
    /feedback
    /goal
    /result
    /status
    
The top item there hints at the most important feature of ROS Actions: they can be cancelled (or *"preempted"*), which we'll learn more about later.  

<a name="rostopic_for_actions" />

The other thing to note is that - where we used the `rosservice` command to interrogate the ROS Services that were active on our ROS network last week - Actions use ROS Topics, so we use `rostopic` commands to interrogate action servers:
1. `rostopic list`: to identify the action servers that are available on the network
1. `rostopic echo`: to view the messages being published by a given action server
1. `rostopic pub`: to call an action from the command line 

<p align="center">
  <img src="figures/wk05/action_msgs.png">
</p>

### The Format of Action Messages

Like Services, Action Messages have multiple parts to them and we need to know what format the action messages take in order to be able to call them.  We don't have a tool like `rossrv` to do this for Actions though, instead we have to use `rosmsg`, or look for the message definition inside the *Action Message Package*.

We ran `rostopic list` to identify our action server in the previous exercise, which told us that there was an action server running called `/camera_sweep_action_server`:

    $ rostopic list
    [some topics...]
    /camera_sweep_action_server/cancel
    /camera_sweep_action_server/feedback
    /camera_sweep_action_server/goal
    /camera_sweep_action_server/result
    /camera_sweep_action_server/status
    [some more topics...]

If we were to then run the `rostopic info` command on any of these (`goal` for instance), this would provide us with the following:

    [TERMINAL 1] $ rostopic info /camera_sweep_action_server/goal
    Type: com2009_actions/CameraSweepActionGoal

    Publishers: None

    Subscribers:
    * /camera_sweep_action_server (http://localhost:#####/)

The `Type` field tells us that the action message belongs to the `com2009_actions` package, and we could find out more about the `goal` message by using `rosmsg show`

    [TERMINAL 1] $ rosmsg show com2009_actions/CameraSweepActionGoal
    std_msgs/Header header
      uint32 seq
      time stamp
      string frame_id
    actionlib_msgs/GoalID goal_id
      time stamp
      string id
    com2009_actions/CameraSweepGoal goal
      float32 sweep_angle
      int32 image_count

In order to call this action server, we need to send a ***goal***, and `rosmsg show` has just told us that there are *two* ***goal*** parameters that we must provide (see the bottom section of the output):

    com2009_actions/CameraSweepGoal goal
      float32 sweep_angle
      int32 image_count

For an action, the ***cancel*** and ***status*** messages are standardised, so the format will always be the same.  The ***feedback***, ***goal*** and ***result*** messages will be designed specifically for any given action server though, and so we need to know about the format of all of these before we attempt to make a call to the action server.  A more convenient way to look at all these message portions at once is to navigate to the package directory and look at the actual message definition.  We know that the messages belong to the `com2009_actions` package, so we can navigate to this using `roscd`:

    [TERMINAL 1] $ roscd com2009_actions

Actions are always contained within an `action` folder inside the package directory, so we can then navigate into this folder using `cd`:

    [TERMINAL 1] $ cd action/

Use the `ll` command again here to view all the action messages within the package.  Here you should see the `CameraSweep.action` message listed.  Run `cat` on this file to view the full message definition:

    [TERMINAL 1] $ cat CameraSweep.action
    #goal
    float32 sweep_angle    # the angular sweep over which to capture images (degrees)
    int32 image_count      # the number of images to capture during the sweep
    ---
    #result
    string image_path      # The filesystem location of the captured images
    ---
    #feedback
    int32 current_image    # the number of images taken
    float32 current_angle  # the current angular position of the robot (degrees)

And there we have it.  You will learn how we use this information to develop Python Action Server & Client nodes in the following exercises.

### Concurrent Activity

An Action Server provides ***feedback*** messages at regular intervals whilst performing an action and working towards its ***goal***.  This is one way that an Action Client can monitor the progress of the action that it has requested.  Another way it can do this is by monitoring the ***status*** of an action.  Both of these features enable *concurrency*, allowing an action client to work on other things whilst waiting for the requested behaviour to be completed by the action server.

#### Exercise 2: Building a Python Action Client Node with Concurrency

1. You should only have one Windows Terminal application instance open now, and this should have three WSL-ROS terminal instances sat idle, waiting for something to do! In **TERMINAL 1** create a new package called `action_exercises` using the `catkin_create_pkg` tool [as you have done previously](Week-4#exercise-1-creating-a-service-server-in-python-and-calling-it-from-the-command-line).  This time, define `rospy`, `actionlib` and `com2009_actions` as dependencies. (Remember to do this in your `~/catkin_ws/src/` folder).
1. Navigate to the `src` folder of this package, create a file called `action_client.py` (using `touch`) and set this to be executable (using `chmod`).        
1. Review the code provided [here](Week-5-Action-Client), and the [explainer](Week-5-Action-Client#explainer), then copy and paste the code into your newly created `action_client.py` file.
1. Then, in **TERMINAL 2**,  use the following launch file to launch the Gazebo simulation (this time in GUI mode) and the `camera_sweep_action_server` at the same time:

        [TERMINAL 2] $ roslaunch com2009_actions turtlebot3.launch

1. In **TERMINAL 1**, use `rosrun` to call the action server with the `action_client.py` node that you have just created.

    The node we have just created, in its current form, uses a *feedback callback function* to perform some operations while the action server is working. In this case, it simply prints the feedback from the server to the terminal.  That's it though, and the `client.wait_for_result()` line still essentially just makes the node wait until the action server has finished doing what we asked it to (by using the `client.send_goal()` function to send a goal).  This still therefore looks a lot like a service, so let's modify this now to really build concurrency into the client node.

1. We want to use the ***status*** message from the action server now, and we can find out a bit more about this as follows:
    1. Use `rostopic info camera_sweep_action_server/status` to find the message type.
    1. Then, use `rosmsg info` using the message type you have just identified to tell you all the status codes that might be returned by the action server.

    You should have identified the following states, listed in the `status_list` portion of the message:

        PENDING=0
        ACTIVE=1
        PREEMPTED=2
        SUCCEEDED=3
        ABORTED=4
        REJECTED=5
        ...

    We can setup the action client to monitor these status codes in a `while` loop, and then perform other operations inside this loop until the action has completed (or has been stopped for another reason).
1. To do this, replace the `client.wait_for_result()` line in the `action_client.py` file with the following code:

    ```python
    rate = rospy.Rate(1)
    i = 1
    print("While we're waiting, let's do our seven-times tables...")
    while client.get_state() < 2:
        print("STATE: Current state code is {}".format(client.get_state()))
        print("TIMES TABLES: {} times 7 is {}".format(i, i*7))
        i += 1
        rate.sleep()
    ```
1. Run the node again and see what happens this time.  Essentially, we know that we can carry on doing other things as long as the status code is less than 2 (either `PENDING` or `ACTIVE`), otherwise either our goal has been achieved, or something else has happened...

### Cancelling (or *Preempting*) an Action

Actions are extremely useful for invoking robotic behaviours or processes that might take a while to complete, but what if something goes wrong, or if we just change our mind and want to stop an action before the goal has been satisfied?  The ability to *preempt* an action is one of the things that makes them so useful.

<a name="preemptive_client" />

#### Exercise 3: Building a Preemptive Python Action Client Node

1. In **TERMINAL 1** you should still be located within the `src` folder of your `action_exercises` package.  If not, then go back there now!  Create a new file called `preemptive_action_client.py` and make this executable.
1. Have a look at the code [here](Week-5-Preemptive-Action-Client), then copy and paste it into the `preemptive_action_client.py` node that you have just created.
    Here, we have built an action client that will cancel the call to the action server if we enter `Ctrl+C` into the terminal.  This is useful, because otherwise the action server would continue to run, even if we had terminated the client.  A lot of the code is similar to the [previous Action Client code](Week-5-Action-Client), but we have built a class structure around this now for more flexibility.  Have a look at [the explainer](Week-5-Preemptive-Action-Client#explainer) and make sure that you understand how it all works.
1. Run this using `rosrun`, let the server take a couple of images and then enter `Ctrl+C` to observe the goal cancelling in action.
1. We can also cancel a goal conditionally, which may also be useful if, say, too much time has elapsed since the call was made, or the caller has been made aware of something else that has happened in the meantime (perhaps we're running out of storage space on the robot and can't save any more images!).  This is all achieved using the `cancel_goal()` method.  Have a go now at introducing an `if` statement into the `while` loop that would cancel the action server once a total of 5 images have been captured.  You should use the `captured_images` data from the ***feedback*** message to trigger this.

### A Summary of ROS Actions

ROS Actions work a lot like ROS Services, but they have the following key differences:
1. They are *asynchronous*: a client can do other things while it waits for an action to complete.
1. They can be *cancelled* (or *preempted*): If something is taking too long, or if something else has happened, then an Action Client can cancel an Action whenever it needs to.
1. They provide feedback to the client, so that it can monitor what is happening and act accordingly (i.e. preempt an action, if necessary).

This mechanism is therefore useful for robotic operations that may take a long time to execute, or where intervention might be necessary.

<a name="cam_swp_act_srv" />

## Creating Action Servers in Python

> **Note:** *Cancel any active processes that you may have running in any of your terminal instances before moving on.*

So far we have looked at how to call an action server, but what about if we actually want to set up our own?  We have been working with an action server in the previous exercises, but so far we haven't really considered how it actually works. First, let's do some detective work... We launched the Action Server using `roslaunch` in [Exercise 1](#action_launch):

    roslaunch com2009_actions camera_sweep.launch

**What does this tell us about the *package* that the action server node is located in?** **Where, in the package directory, is this node likely to be located?**  **How might we find out the name of the Python node from the `camera_sweep.launch` file?**

There are plenty of clues there, so once you have identified the name and the location of the source code, open it up in the IDE (Atom, or Visual Studio Code) and have a look through it to see how it all works.

Don't worry too much about all the content associated with obtaining and manipulating camera images in there, we'll learn more about this [next week](Week-6).  Instead, focus on the general overall structure of the code and the way that the action server is implemented.

As a starting point, consider the way in which the action server is initialised and the way a callback function is defined to contain all the code that will be executed when the action is called:

```python
self.actionserver = actionlib.SimpleActionServer("/camera_sweep_action_server", 
    CameraSweepAction, self.action_server_launcher, auto_start=False)
self.actionserver.start()
```

Look at how a `/cmd_vel` publisher and an `/odom` subscriber have been built into the Server as external self-contained modules to simplify the process of obtaining odometry data and controlling the robot, whilst keeping the actual action server code itself more concise:

```python
self.robot_controller = MoveTB3()
self.robot_odom = TB3Odometry()
```

These modules are also located in the same directory as the Action Server node.  Open these up too and have a look what's going on there.

Look inside the action server callback function to see how the camera sweep operation is performed once the action has been called:

```python
def action_server_launcher(self, goal):
    ...
```

Consider the error checking that is performed on the `goal` input variables, and how the call to the action server is aborted should any of these goal requests be invalid:

```python
success = True
if goal.sweep_angle <= 0 or goal.sweep_angle > 180:
    print("Invalid sweep_angle.  Select a value between 1 and 180 degrees.")
    success = False
    ...

if not success:
    self.actionserver.set_aborted()
    return
```

Consider how preemption is implemented in the server, and how an Action is stopped on receipt of a preempt request:

```python    
if self.actionserver.is_preempt_requested():
```

Also have a look at the way a `feedback` message is constructed and published by the server:

```python
self.feedback.current_image = i
self.feedback.current_angle = abs(self.robot_odom.yaw)
self.actionserver.publish_feedback(self.feedback)
```

Finally, review the way in which a `result` message is constructed, how the server registers that the action has been completed successfully, and how the `result` message is then published to the caller.

```python
self.result.image_path = self.base_image_path
self.actionserver.set_succeeded(self.result)
self.robot_controller.stop()
```
#### Exercise 4: Developing an Obstacle Avoidance Behaviour using an Action Server

Knowing what you now know about ROS Actions, **do you think the Service Server/Client systems that we developed last week were actually appropriate use cases for ROS Services?**  Probably not!  In fact, *Action* Server/Client methods would have probably been more appropriate! 

Over the next two exercises, using everything you have learnt so far and improving on what we did in Exercise 4 last week, you are now going to construct your own Action Server and Client nodes to make your robot perform a search of its environment.

**Step 1**

In **TERMINAL 1** navigate to the `src` folder of your `action_exercises` package, create two Python scripts: one called `search_server.py` and the other called `search_client.py` and then make sure these files are both executable.

**Step 2**

Start by programming your `search_server.py` action server node:
1. The action server should make the robot move forwards until an obstacle is detected ahead of it.
1. Similarly to the *Service Server* that you created last week, your *Action Server* here should be configured to accept two ***goal*** parameters:
    1. The speed (in m/s) at which to move forwards when the action server is called.  Consider doing some error checking on this to make sure a velocity request is less than the maximum speed that the robot can move (0.26 m/s)!
    1. The distance (in meters) at which the robot should stop ahead of any objects or boundary walls that it has detected in front of it. To do this you will need to subscribe to the `/scan` topic.  Be aware that an object may not be directly in front of your robot, so you may need to monitor a range of LaserScan data-points to make the collision avoidance behaviour effective (use `numpy` to help you with this, and keep reading for more info...).
1. Whilst your server performs its task it should provide the following ***feedback*** to the Action Caller:
    1. The distance travelled (in meters) since the current action was initiated.

    To do this you will need to subscribe to the `/odom` topic.  Remember that your robot's orientation shouldn't change in the course of a single action call, only its `linear.x` and `linear.y` positions should vary.  Bear in mind however that the robot won't necessarily be moving along the `X` or `Y` axis, so you will need to consider the total distance travelled in the `X-Y` plane.  You should have done this in the [Week 3 Move Square Exercise](Week-3#exercise-1-make-your-robot-follow-a-square-motion-path), so refer to this if you need a reminder. 
1. Finally, on completion of the action, your server should provide the following ***result***:
    1. The *total* distance travelled (in meters) over the course of the action.
    1. The distance to the nearest obstacle up ahead, as detected by the LiDAR sensor (this should be the same, or very close to, the distance that was provided by the Action Client in the ***goal***).
    1. The angle at which the nearest obstacle is situated in front of the robot.
1. An action message has been created for you for this exercise, which is available in the `com2009_actions` package and is called `Search.action`.  Navigate to the `action` folder of the `com2009_actions` package directory to find out everything you need to know about this action message in order to develop your Action Server (and Client) nodes appropriately.
1. Use [the Camera Sweep Action Server that you reviewed earlier](#cam_swp_act_srv) to help you build this node in the right way:
    1. To begin with, copy the contents of the `camera_sweep.py` node into your `search_server.py` file then modify it to your own needs...
    1. Take a similar approach: use the same class structure and use the same `actionlib` calls, modified to your own requirements.  
    1. Use the `move_tb3.py` and `tb3_odometry.py` modules from the `com2009_actions` package for this too.  You'll need to copy them across to your `action_exercises/src` folder though, so that your `search_server.py` node can use them.  In **TERMINAL 1** you should already be located in the `src` folder of your `action_exercises` package so, from there, copy the files as follows:
            
            [TERMINAL 1] $ cp ~/catkin_ws/src/com2009_actions/src/move_tb3.py ./

        and:

            [TERMINAL 1] $ cp ~/catkin_ws/src/com2009_actions/src/tb3_odometry.py ./
    
    1. The `camera_sweep.py` code contains a subscriber to a camera image topic... you could modify this to subscribe to the `/scan` topic instead, to obtain your LaserScan data.  Use [this code example](Week-5-LaserScan-Callback-Function) to help you modify the callback function.

**Step 3**

Next, program your `search_client.py` action client:
1. Use the Client node that you developed in [Exercise 3](#preemptive_client) as a guide to help you with this: copy the code across from your `preemptive_action_client.py` node into your new `search_client.py` file and start editing from there.
1. The client needs to issue a correctly formatted goal to the server.
1. The client should be programmed to monitor the feedback data from the Server.  If it detects from this that the robot has travelled a distance greater than 2 meters without coming into contact with an obstacle, then it should cancel the current action call using the `cancel_goal()` `actionlib` method.
1. Be sure to return to your `search_server.py` server node to also program the correct behaviours on receipt of a preempt request too. 
1. Have a go at reorienting your robot in between successive action calls (using the `turtlebot3_teleop` node), to make sure that it is robustly stopping in front of obstacles when approaching them from a range of different angles, and to ensure that your preemption functionality works correctly.

**Testing**

As you develop your action server/client nodes for this exercise there are two simulated environments that you might wish to use.  The following command will launch into the simulated world that you will already be familiar with from earlier on:

    $ roslaunch turtlebot3_gazebo turtlebot3_stage_2.launch

Or, for something a bit more challenging, you might want to try this one instead:

    $ roslaunch turtlebot3_gazebo turtlebot3_stage_4.launch

#### Exercise 5: Implementing a Search Strategy (Advanced)

> **Note:** *By now you may be worn out from everything you have done so far this week! This next exercise builds on what you have done in Exercise 4, turning it into a true and autonomous robotic search behaviour.  This will take a bit more time, and we don't expect you to complete this during the lab, but we'd encourage you to give it a go in your own time if you can (go on, you can do it!)*

What you have developed in the previous exercise can be used as the basis for an effective robot search strategy.  Up to now, your Action Client node should have the capability to call your `Search.action` server to make the robot move forwards by 2 meters, or until it reaches an obstacle (whichever occurs first).  Now you need to modify your search client node so that it makes successive calls to the action server:
1. In between action calls, the client should make the robot turn on the spot to face a different direction, and then issue a further action call to make the robot move forwards in this new direction until an object is detected again.
1. The client could select an angular position at random, or it could use information from the ***result*** of the last action call to inform it of where to turn next, i.e. if the action has completed and has informed the client that it detected an object at an angle of 10&deg; *anti-clockwise* from the front of the robot, then the client may then choose to turn the robot *clockwise* to move away from this before it issues its next action call.
1. Through this process the robot will (somewhat randomly) travel around its environment safely, stopping before it crashes into any obstacles and reorienting itself every time it stops moving forwards.  This is effectively an implementation of a basic robot search strategy: consider if you had SLAM active throughout this - your robot could be building up a map of its environment in the background as it slowly explored every part of it!
1. (Optional) For convenience, create a launch file in your package called `search.launch` to launch both the action server and the client simultaneously.
1. **Can you program this behaviour robustly so that your robot can search an environment for at least 1 minute without coming into contact with any obstacles?**

## Wrapping Up

In this week's session you have learnt how ROS Actions work and why they are useful.  You have learnt how to develop Action Client Nodes in Python which can perform other tasks concurrently to the action they have requested, and can also cancel the requested action as required.  You have learnt how to use standard ROS tools to interrogate the topic messages used by an action server, allowing you to build clients to call them, and to also allow you to build standalone action servers yourself using bespoke Action messages.  Finally, you have harnessed this communication method to implement a genuine robotic search behaviour. 

### Topics, Services or Actions: *Which to Choose?*

You should now have developed a good understanding of the three communication methods that are available within ROS to facilitate communication between ROS Nodes.  Through this course you have gained practical experience in using all three of these, but you may still be wondering how to select the appropriate one for a certain robot task... 

[This page on the ROS.org website](https://wiki.ros.org/ROS/Patterns/Communication#Communication_via_Topics_vs_Services_vs_X) summarises all of this very nicely (and briefly), so you should have a read through this to make sure you know what's what.  In summary though:
* **Topics**: Are most appropriate for broadcasting continuous data-streams such as sensor data and robot state information, and for publishing data that is likely to be required by a range of Nodes across a ROS network.
* **Services**: Are most appropriate for very short procedures like *quick* calculations (inverse kinematics etc.) and performing short discrete actions that are unlikely to go wrong or will not need intervention (e.g. turning on a warning LED when a battery is low).
* **Actions**: Are most appropriate for longer running tasks (like moving a robot), for longer processing calculations (processing the data from a camera stream) or for operations where we *might* need to change our mind and do something different or cancel an invoked behaviour part way through.
    
### Saving your work

Remember to save the work you have done here today by running the `rosbackup` script in any idle WSL-ROS Terminal Instance *now*:

    $ rosbackup.sh


<p align="center">
  <strong>Navigating This Wiki:</strong><br />
  <a href="Week-4">&#8592; Week 4: ROS Services</a> |
  <a href="Week-6">Week 6: Cameras, Machine Vision & OpenCV &#8594;</a>
</p>