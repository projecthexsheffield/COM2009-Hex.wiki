## Week 5 ROS Actions: Some suggestions for creating a LaserScan callback function

Assuming that you have already configured a subscriber within your code to subscribe to the `/scan` topic and obtain LaserScan data from the LiDAR sensor (and assuming that you are using a Python Class structure here too):

```python
self.subscriber = rospy.Subscriber('/scan', LaserScan, self.scan_callback)
```

And assuming that you have already imported the LaserScan message type correctly at the start of your code:

```python
from sensor_msgs.msg import LaserScan
```

You could then develop your callback function (called `scan_callback` in this case) using the approach illustrated below.  **Note:** this also requires the `numpy` Python library, which would *also* need to be imported at the start of your code in the following way:

```python
import numpy as np
```

The `scan_callback` could then be developed to obtain a 40&deg; arc of LaserScan data ahead of the robot:

```python
def scan_callback(self, scan_data):
    # From the front of the robot, obtain a 20 degree 
    # arc of scan data either side of the x-axis 
    left_arc = scan_data.ranges[0:21]
    right_arc = scan_data.ranges[-20:]
    # combine the "left_arc" and "right_arc" data arrays, flip them so that 
    # the data is arranged from left (-20 degrees) to right (+20 degrees)
    # then convert to a numpy array
    front_arc = np.array(left_arc[::-1] + right_arc[::-1])

    # Create another numpy array which represents the angles 
    # (in degrees) associated with each of the data-points in 
    # the "front_arc" array above:
    arc_angles = np.arange(-20, 21)

    # Obtain the minimum distance measurement within the "front_arc" array,
    # determine the associated angle and broadcast this across the class 
    self.min_distance = front_arc.min()
    self.object_angle = arc_angles[np.argmin(front_arc)]
```

What we are doing here is illustrated in the figure below:

<p align="center">
  <img src="figures/wk05/laserscan_data.png">
</p>