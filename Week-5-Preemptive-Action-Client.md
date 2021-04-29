## Week 5 ROS Actions: Preemptive Client Node

<a name="code" />

#### The Code

Copy **all** of the code below into your `preemptive_action_client.py` file.  Then, review the explainer [(below)](#explainer) to understand how this all works.

```python
#! /usr/bin/env python

import rospy
import actionlib

from com2009_actions.msg import CameraSweepAction, CameraSweepGoal

class action_client:
   
    def feedback_callback(self, feedback_data):
        self.captured_images = feedback_data.current_image
        print('FEEDBACK: Current yaw: {:.1f} degrees. Image(s) captured so far: {}...'.format(feedback_data.current_angle, 
            self.captured_images))

    def __init__(self):
        self.captured_images = 0
        self.action_complete = False
        
        rospy.init_node('camera_sweep_action_client')

        self.rate = rospy.Rate(1)

        self.goal = CameraSweepGoal()

        self.client = actionlib.SimpleActionClient('/camera_sweep_action_server', 
                    CameraSweepAction)
        self.client.wait_for_server()

        rospy.on_shutdown(self.shutdown_ops)

    def shutdown_ops(self):
        if not self.action_complete:
            rospy.logwarn("Received a shutdown request. Cancelling Goal...")
            self.client.cancel_goal()
            rospy.logwarn("Goal Cancelled")
            print("RESULT: {} image(s) saved.".format(self.captured_images))

    def send_goal(self, images, angle):
        self.goal.sweep_angle = angle
        self.goal.image_count = images
        
        # send the goal to the action server:
        self.client.send_goal(self.goal, feedback_cb=self.feedback_callback)

    def main(self):
        self.send_goal(images = 10, angle = 90)
        i = 1
        print("While we're waiting, let's do our seven-times tables...")
        while self.client.get_state() < 2:
            print("STATE: Current state code is {}".format(self.client.get_state()))
            print("TIMES TABLES: {} times 7 is {}".format(i, i*7))
            i += 1
            self.rate.sleep()
        self.action_complete = True
        print("RESULT: Action State = {}".format(self.client.get_state()))
        print("RESULT: {} images saved to {}".format(self.captured_images, self.client.get_result()))

if __name__ == '__main__':
    ac_object = action_client()
    try:
        ac_object.main()
    except rospy.ROSInterruptException:
        pass
```

<a name="explainer" />

#### The Code Explained:

Our imports are all exactly the same as last time here.  The main difference now though is that everything else is now contained within a Python Class:

```python
class action_client:
```
The *feedback callback function* is exactly the same, except we are now making the `captured images` variable available across the whole class using the `self` prefix (previously this was achieved using the `global` statement).

```python
def feedback_callback(self, feedback_data):
    self.captured_images = feedback_data.current_image
    print('FEEDBACK: Current yaw: {:.1f} degrees. Image(s) captured so far: {}...'.format(feedback_data.current_angle, 
        self.captured_images))
```

We now have an `__init__` method inside the class, which will be executed as soon as the class is instantiated (later in the code).  Here, we do all our initialisations:
* Initialise some variables (`captured_images`, `action_complete`) and make them available throughout the class by assigning them to `self`
* Initialise the node 
* Create the action ***goal*** object, which will be populated later
* Create a connection to the action server
* Specify a function to be executed when the node is stopped

```python
def __init__(self):
    self.captured_images = 0
    self.action_complete = False
    
    rospy.init_node('camera_sweep_action_client')

    self.rate = rospy.Rate(1)

    self.goal = CameraSweepGoal()

    self.client = actionlib.SimpleActionClient('/camera_sweep_action_server', 
                CameraSweepAction)
    self.client.wait_for_server()

    rospy.on_shutdown(self.shutdown_ops)
```

The actual shutdown operations are then defined within the `shutdown_ops` function.  This is how we make sure that the current goal is cancelled (using `cancel_goal()`), so that it doesn't just keep on running when this node is stopped prematurely (before the action has completed).  This function will also execute when the action server completes successfully, so we use an `action_complete` flag to check whether this is the case (i.e. **don't** attempt to cancel the goal if it has already finished!):

```python
def shutdown_ops(self):
    if not self.action_complete:
        rospy.logwarn("Received a shutdown request. Cancelling Goal...")
        self.client.cancel_goal()
        rospy.logwarn("Goal Cancelled")
        print("RESULT: {} image(s) saved.".format(self.captured_images))
```

The way the goal is defined and issued to the server is exactly the same as before, except this time it's done within a class method, so that it can be called from `main()`:

```python
def send_goal(self, images, angle):
    self.goal.sweep_angle = angle
    self.goal.image_count = images
    
    # send the goal to the action server:
    self.client.send_goal(self.goal, feedback_cb=self.feedback_callback)
```

Inside the `main()` method, we then call the goal and then do exactly the same as we did before: monitor the ***state*** of the action with a `while` loop, do some concurrent operations (times tables!), and print the action ***result*** on completion (assuming the node hasn't been shutdown before the action completes).

```python
def main(self):
    self.send_goal(images = 10, angle = 90)
    i = 1
    print("While we're waiting, let's do our seven-times tables...")
    while self.client.get_state() < 2:
        print("STATE: Current state code is {}".format(self.client.get_state()))
        print("TIMES TABLES: {} times 7 is {}".format(i, i*7))
        i += 1
        self.rate.sleep()
    self.action_complete = True
    print("RESULT: Action State = {}".format(self.client.get_state()))
    print("RESULT: {} images saved to {}".format(self.captured_images, self.client.get_result()))
```

The only difference is that we set the `action_complete` flag to `True` if the action manages to complete successfully.

Finally, this bit at the end actually launches the action server by instantiating the class (as `ac_object`) and then running the `main()` class method within it, all of which we have defined above.

```python
if __name__ == '__main__':
    ac_object = action_client()
    try:
        ac_object.main()
    except rospy.ROSInterruptException:
        pass
```