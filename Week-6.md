# Cameras, Machine Vision & OpenCV

*You should be able to complete this week's work within the allotted 2-hour lab session.*

## Introduction

This week we are *finally* going to make use of that camera that has been sat on top of our robot for the last 5 weeks!  Last week you got a bit of a sneak preview of how we work with images within ROS nodes and this week you will explore this in more depth.  You will learn how to capture images and process them, and build further intelligence into your robot by using the information that is obtain from its camera to inform decision making and control.  

### Intended Learning Outcomes

By the end of this week's lab session, you will be able to:
1. Use a range of ROS tools to interrogate camera image topics on a ROS Network and view the images being streamed to them.
1. Use the computer vision library *OpenCV* with ROS, to obtain camera images and process them in real-time.  
1. Apply filtering processes to isolate objects of interest within an image.
1. Develop object detection and location nodes and harness this information to control a robot's position.
1. Develop this further to implement a line following behaviour.

## Getting Started

Launch your WSL-ROS environment by running the WSL-ROS shortcut in the Windows Start Menu.  Remember to restore your work from last week by running the **restore** script in the Ubuntu terminal instance that should now be active (**TERMINAL 1**):

    [TERMINAL 1] $ rosrestore.sh

### Downloading the Week 6 Package

Similarly to last week, you'll need to download and compile an additional package for this week's lab session. 

1. First make sure that you are located in your home directory:

        [TERMINAL 1] $ cd ~

1. Then, download the `week6.sh` build file:

        [TERMINAL 1] $ wget https://raw.githubusercontent.com/tom-howard/com2009_vision/master/install/week6.sh

1. Make this file executable using `chmod` and then run it:
    1. `[TERMINAL 1] $ chmod +x week6.sh`
    2. `[TERMINAL 1] $ ./week6.sh`

1. The following message should appear to indicate that everything as been installed correctly:

        [Info] Done.

### Launching the Robot Simulation

This week we will start by working with a simulation located in the `com2009_vision` package that we have just downloaded.  In **TERMINAL 1**, use the following launch file to load Gazebo, the TurtleBot3 Waffle and the simulated world:

    [TERMINAL 1] $ roslaunch com2009_vision coloured_pillars.launch

This will launch your robot in a familiar, but *slightly* modified version of last week's environment:

<p align="center" >
  <img src="figures/wk06/gz_coloured_pillars.png">
</p>

## Working with Cameras and Images in ROS

### Camera Topics and Data

There are a number of tools that we can use to view the live images that are being captured by a robot in ROS.  As with *all* robot data, these streams are published to *topics*, so we firstly need to identify those topics.

In a new terminal instance (**TERMINAL 2**), run `rostopic list` to see the full list of topics that are currently active on our system.  Conveniently, all the topics related to our robot's *camera* - and the data coming from it - are prefixed with `camera`!  Filter the `rostopic list` output using `grep`, to only show those topics that are camera-specific:

    [TERMINAL 2] $ rostopic list | grep /camera

This should provide the following filtered list:

    /camera/depth/camera_info
    /camera/depth/image_raw
    /camera/depth/points
    /camera/parameter_descriptions
    /camera/parameter_updates
    /camera/rgb/camera_info
    /camera/rgb/image_raw
    /camera/rgb/image_raw/compressed
    /camera/rgb/image_raw/compressed/parameter_descriptions
    /camera/rgb/image_raw/compressed/parameter_updates
    /camera/rgb/image_raw/compressedDepth
    /camera/rgb/image_raw/compressedDepth/parameter_descriptions
    /camera/rgb/image_raw/compressedDepth/parameter_updates
    /camera/rgb/image_raw/theora
    /camera/rgb/image_raw/theora/parameter_descriptions
    /camera/rgb/image_raw/theora/parameter_updates

The [real TurtleBot3 Waffles that we have at the university](Home#tb3) have a slightly different camera module to that used in the *simulated robots* that we are working with here.  Despite this though, the camera data on our real robots is published to topics using the same ROS message formats as used in simulation, making it fairly straight-forward to transfer nodes that we develop in simulation here onto the real robots.

The first items in the list of camera topics above indicate that we have *depth* information available here.  Much like the real robots, the simulated versions that we are working with here also have a camera module capable of determining depth information as well as simply capturing images.  Remember from Week 3 though, that we also have [a very capable LiDAR sensor to give us this type of information too](Week-3#laser-displacement-data-and-the-lidar-sensor), and so we won't really be using the depth capabilities of our camera for this session.

The main thing we are actually interested in here is the *RGB images* that are captured by the camera, and the key topic that we'll therefore be using this week is:

    /camera/rgb/image_raw

Run `rostopic info` on this to identify the message *type*.  **What *type* of message is used on this topic, and which *package* is this message derived from?**

Now, run `rosmsg info` on this message type to find out exactly what information is published to the topic.  You should end up with a list that looks like this:

    std_msgs/Header header
      uint32 seq
      time stamp
    string frame_id
    uint32 height
    uint32 width
    string encoding
    uint8 is_bigendian
    uint32 step
    uint8[] data

Using `rostopic echo` and the information about the topic message (as shown above) **determine the *size* of the images that our robot's camera will capture (i.e. its *dimensions*, in pixels)**.  It will be quite important to know this when we start manipulating these camera images later on. 

Finally, considering the list above again, **which part of the message do you think contains the *actual image data*?**

<a name="viz" />

### Visualising Camera Streams

We can *view* the images being streamed to the above topic (in real-time) in a variety of different ways and we will explore a couple of these now.

One way is to use *RViz*, which can be launched using the following `roslaunch` command:

    [TERMINAL 2] $ roslaunch turtlebot3_gazebo turtlebot3_gazebo_rviz.launch

Once RViz launches, find the camera item in the left-hand panel and tick the checkbox next to it.  This should open up a camera panel with a live stream of the images being obtained from the robot's camera!  The nice thing about this is that the real-time LiDAR data will also be overlaid on top of the images too!

<p align="center" >
  <img src="figures/wk06/rviz_camera_stream.png">
</p>

Close down RViz by entering `Ctrl+C` in **TERMINAL 2**.  

#### Exercise 1: Using the `rqt_image_view` node whilst changing the robot's viewpoint

Another tool we can use to view camera data-streams is the `rqt_image_view` node.

1. To launch this, use `rosrun` as follows:

        [TERMINAL 2] $ rosrun rqt_image_view rqt_image_view

    > **Note:** *You might see some errors when you run this but don't worry about them, the `rqt_image_view` node should still launch with no problems.*
    
    <p align="center" >
      <img src="figures/wk06/rqt_img_view.png">
    </p>

    This is a nice tool that allows us to easily view images that are being published to any camera topic on the ROS network.  Another useful features is the ability to capture those images and save them (as `.jpg` files) to the filesystem: See the "Save as image" button highlighted in the figure above.  This might be useful to us later on in this week's session.

1. Click the drop-down box in the top left of the window to select an image topic to display.  Select `/camera/rgb/image_raw`.

1. Keep this window open now, and launch a new terminal instance (**TERMINAL 3**).

1. [Launch the `turtlebot3_teleop` node](Week-1#teleop) and rotate your robot on the spot, keeping an eye on the `rqt_image_view` window as you do this.  Stop the robot once one of the coloured pillars in the arena is roughly in the centre of the robot's field of vision, then close the `turtlebot3_teleop` node and the `rqt_image_view` node by entering `Ctrl+C` in **TERMINAL 3** and **TERMINAL 2** respectively.

<a name="opencv" />

## OpenCV and ROS

[OpenCV](https://opencv.org/) is a mature and powerful computer vision library designed for performing real-time image analysis, and it is therefore extremely useful for robotic applications.  The library is cross-platform and there is a Python API (`cv2`), which we will be using to do some computer vision tasks of our own during this week's lab session.  While we can work with OpenCV using Python straight away (via the API), the library can't directly interpret the native image format used by the image *messages* published to the ROS `/camera` topics that we identified earlier, so there is an *interface* that we need to use.  The interface is called [CvBridge](http://wiki.ros.org/cv_bridge), which is a *ROS package* that handles the conversion between ROS and OpenCV image formats.  We'll therefore need to use these two libraries (OpenCV and CvBridge) hand-in-hand when developing ROS nodes to perform computer vision related tasks.

<a name="ex_obj_detect" />

#### Exercise 2: Object Detection

One common job that we often want a robot to perform is object detection, and we will illustrate how this can be achieved by *colour filtering* to detect the coloured pillar that your robot should now be looking at.  In this exercise you will learn how to use OpenCV to capture images, filter them and perform other analysis to confirm the presence and location of features that we might be interested in.

**Step 1**

1. First create a new package in your `catkin_ws/src` directory called `vision_exercises` with `rospy`, `cv_bridge`, `sensor_msgs` and `geometry_msgs` as dependencies.
1. In the `src` folder of the package you have just created, create a new Python file called `object_detection.py`.  **What else do we need to do to this file before we can run it?!  *Do it now!***
1. Copy the code [here](Week-6-Object-Detection), save the file, then review the code [explainer](Week-6-Object-Detection#explainer) so that you understand how this node works, and what should happen when you run it.
1. Run the node using `rosrun`.
1. As you should know from reading the explainer, the node has just obtained an image and saved it to a location on the filesystem.  Navigate to this filesystem location and view the image using `eog`.

What you may have noticed from the terminal output when you ran the `object_detection.py` node is that the robot's camera captures images at a native size of 1080x1920 pixels (you should already know this from interrogating the `/camera/rgb/image_raw/width` and `/height` messages using `rostopic echo` earlier).  That's over 2 million pixels in total in a single image (2,073,600 pixels per image, to be exact), each pixel having a blue, green and red value associated with it - so that's a lot of data in a single image file! **The size of the image file (in bytes) was actually printed to the terminal when you ran the `object_detection.py` node... *how big was it exactly?***

Processing an image of this size is therefore hard work for a robot: any analysis we do will be slow and any raw images that we capture will occupy a considerable amount of storage space.  The next step then is to reduce this down by cropping the image to a more manageable size.

**Step 2**

We're going to modify the `object_detection.py` node now to:
* Capture a new image in its native size
* Crop it down to focus in on a particular area of interest
* Save both of the images (the cropped one should be much smaller than the original).

1. In your `object_detection.py` node locate the line:

    ```python
    show_and_save_image(cv_img, img_name = "step1_original")
    ```

1. **Underneath this**, add the following additional lines of code:

    ```python
    crop_width = width - 400
    crop_height = 400
    crop_y0 = int((width / 2) - (crop_width / 2))
    crop_z0 = int((height / 2) - (crop_height / 2))
    cropped_img = cv_img[crop_z0:crop_z0+crop_height, crop_y0:crop_y0+crop_width]

    show_and_save_image(cropped_img, img_name = "step2_cropping")
    ```

1. Run the node again.  
    
    > **Note:** *Images are only saved once you close down the corresponding pop-up window.  Make sure you close all of these pop-up windows down after viewing them  (i.e. don't just minimise them) to ensure that your images are saved to the filesystem and the node executes successfully.*

    The code that you have just added here has created a new image object called `cropped_img`, from a subset of the original by specifying a desired `crop_height` and `crop_width` relative to the original image dimensions.  Additionally, we have also specified *where* in the original image (in terms of pixel coordinates) we want this subset to start, using `crop_y0` and `crop_z0`. This process is illustrated in the figure below:

    <p align="center" >
      <img src="figures/wk06/od1_cropping.png">
    </p>
    
    <a name="img_cropping" />

    The original image (`cv_img`) is cropped using a process called slicing:

    ```python
    cropped_img = cv_img[crop_z0:crop_z0+crop_height, crop_y0:crop_y0+crop_width]
    ```
    This may seem quite confusing, but hopefully the figure below illustrates what's going on here:

    <p align="center" >
      <img src="figures/wk06/img_slicing.png">
    </p>

**Step 3**

As discussed above, an image is essentially a series of pixels each with a blue, green and red value associated with it to represent the actual image colours.  From the original image that we have just obtained and cropped, we *then* want to get rig of any colours other than those associated with the pillar that we want the robot to detect.  We therefore need to apply a *filter* to the pixels, which we will ultimately use to discard any pixel data that isn't related to the coloured pillar, whilst retaining data that is.  

This process is called *masking* and, to achieve this, we need to set some colour thresholds.  This can be difficult to do in a standard Blue-Green-Red (BGR) or Red-Green-Blue (RGB) colour space, and you can see a good example of this in [this article from RealPython.com](https://realpython.com/python-opencv-color-spaces/).  We will apply some of the steps discussed in this article to convert our cropped image into a [Hue-Saturation-Value (HSV)](https://en.wikipedia.org/wiki/HSL_and_HSV) colour space instead, which makes the process of colour masking a bit easier.

1. First, analyse the *Hue* and *Saturation* values of the cropped image.  To do this, run the following ROS Node, located in the `com2009_vision` package, supplying the path to your cropped image as an additional argument:

    <a name="img_cols_node" />

        [TERMINAL 2] $ rosrun com2009_vision image_colours.py /home/student/myrosdata/week6_images/step2_cropping.jpg

1. The node should produce a scatter plot, illustrating the Hue and Saturation values of each of the pixels in the image. Each data point in the plot represents a single image pixel and each is coloured to match its RGB value:

    <p align="center" >
      <img src="figures/wk06/od2_hs_scatter.png">
    </p>

1. You should see from the image that all the pixels related to the coloured pillar in the arena that we want to detect are clustered together.  We can use this information to specify a range of Hue and Saturation values that can be used to mask our image: filtering out any colours that sit outside of this range and thus allowing us to isolate the pillar.  The pixels also have a *Value* (or *"Brightness"*), which isn't shown in this plot.  As a rule of thumb, a range of brightness values between 100 and 255 generally works quite well.

    <p align="center" >
      <img src="figures/wk06/od3_hs_thresholds.png">
    </p>

    In this case then, we select upper and lower HSV thresholds as follows:

        lower_threshold = (115, 225, 100)
        upper_threshold = (130, 255, 255)

    Use the plot that has been generated here to determine your own upper and lower thresholds.
    
    <a name="bw_and" />

    OpenCV contains a built-in function to detect which pixels of an image fall within a specified HSV range: `cv2.inRange()`.  This outputs a matrix, the same size and shape as the number of pixels in the image, but containing only `True` (`1`) or `False` (`0`) values, illustrating which pixels *do* have a value within the specified range and which don't.  This is known as a *Boolean Mask* (essentially, a series of ones or zeroes).  We can then apply this mask to the image, using a [Bitwise AND](https://en.wikipedia.org/wiki/Bitwise_operation#AND) operation, to get rid of any image pixels whose mask value is `False` and keep any flagged as `True` (or *in range*).

1. To do this, first locate the following line in your `object_detection.py` node:

    ```python
    show_and_save_image(cropped_img, img_name = "step2_cropping")
    ```

1. Underneath this, add the following:

    ```python
    hsv_img = cv2.cvtColor(cropped_img, cv2.COLOR_BGR2HSV)
    lower_threshold = (115, 225, 100)
    upper_threshold = (130, 255, 255)
    img_mask = cv2.inRange(hsv_img, lower_threshold, upper_threshold)

    show_and_save_image(img_mask, img_name = "step3_image_mask")
    ```

1. Now, run the node again. *Three* images should be generated and saved now.  As shown in the figure below, the third image should simply be a black and white representation of the cropped image, where the white regions should indicate the areas of the image where pixel values fall within the HSV range specified earlier.  Notice (from the text printed to the terminal) that the cropped image and the image mask have the same dimensions, but the image mask file has a significantly smaller file size.  While the mask contains the same number of pixels, these pixels only have a value of `1` or `0`, whereas - in the cropped image of the same pixel size - each pixel has a Red, Green and Blue value: each ranging between `0` and `255`, which represents significantly more data.

    <p align="center" >
      <img src="figures/wk06/od4_masking.png">
    </p>

<a name="bitwise_and" />

**Step 4**

Finally, we can apply this mask to the cropped image, generating a final version of it where only pixels marked as `True` in the mask retain their RGB values, and the rest are simply removed.  [As discussed earlier](#bw_and), we use a *Bitwise AND* operation to do this and, once again, OpenCV has a built-in function to do this: `cv2.bitwise_and()`.
1. Locate the following line in your `object_detection.py` node:

    ```python
    show_and_save_image(img_mask, img_name = "step3_image_mask")
    ```

1. And, underneath this, add the following:

    ```python
    filtered_img = cv2.bitwise_and(cropped_img, cropped_img, mask = img_mask)

    show_and_save_image(filtered_img, img_name = "step4_filtered_image")
    ```
1. Run this node again, and a fourth image should also be generated now, this time showing the cropped image taken from the robot's camera, but only containing data related to coloured pillar, with all other background image data removed (and rendered in black):

    <p align="center" >
      <img src="figures/wk06/od5_filtering.png">
    </p>

### Image Moments

You have now successfully isolated an object of interest within your robot's field of vision, but perhaps we want to make our robot move towards it, or - conversely - make our robot navigate around it and avoid crashing into it!  We therefore *also* need to know the *position* of the object in relation to the robot's viewpoint, and we can do this using *image moments*.

The work we have just done above resulted in us obtaining what is referred to as a colour *blob*.  OpenCV also has built-in tools to allow us to calculate the centroid of a blob of colour like this, allowing us to determine where exactly within an image the object of interest is located (in terms of pixels).  This is done using the principle of *image moments*: essentially statistical parameters related to an image, telling us how a collection of pixels (i.e. the blob of colour that we have just isolated) are distributed within it.  [You can read more about Image Moments here](https://theailearner.com/tag/image-moments-opencv-python/) and - from this - we can learn that the central coordinates of a colour blob can be obtained by considering some key moments of the *image mask* that we obtained from thresholding earlier:
* <code>M<sub>00</sub></code>: the sum of all non-zero pixels in the image mask (i.e. the size of the colour blob, in pixels)
* <code>M<sub>10</sub></code>: the sum of all the non-zero pixels in the horizontal (y) axis, weighted by *row* number
* <code>M<sub>01</sub></code>: the sum of all the non-zero pixels in the vertical (z) axis, weighted by *column* number

> **Note:** *We refer to the *horizontal* as the *y* axis and the *vertical* as the *z* axis here to match the terminology that we have used previously to define [our robot's principal axes](Week-2#fig_principal_axes).*

We don't really need to worry about the derivation of these moments too much though.  OpenCV has a built-in `moments()` function that we can use to obtain this information from an image mask (such as the one that we generated earlier):

    m = cv2.moments(img_mask)

So, using this we can obtain the y and z coordinates of the blob centroid quite simply:

    cy = m['m10']/(m['m00']+1e-5)
    cz = m['m01']/(m['m00']+1e-5) 

Notice, that we are adding a very small number to the <code>M<sub>00</sub></code> moment here to make sure that the divisor in the above equations is never zero and thus ensuring that we never get caught out by any "divide-by-zero" errors.  **When might this be the case?**

<p align="center" >
  <img src="figures/wk06/od6_centroid.png">
</p>

Once again, there is a built-in OpenCV tool that we can use to add a circle onto an image to illustrate the centroid location within the robot's viewpoint: `cv2.circle()`.  This is how we produced the red circle that you can see in the figure above.  You can see how this is implemented in [a complete worked example of the `object_detection.py` node](Week-6-Object-Detection-Complete) from the previous exercise. 

In our case, we can't actually change the position of our robot in the z axis, so the `cz` centroid component here might not be that important to us for navigation purposes.  We may however want to use the centroid coordinate `cy` to understand where a feature is located *horizontally* in our robot's field of vision, and use this information to turn towards it (or away from it, depending on what we are trying to achieve).  We'll look at this in a bit more detail now.

#### Exercise 3: Locating image features using *Image Moments*

Inside the `com2009_vision` package that you downloaded at the start of this session there is a node that has been developed to illustrate how all the OpenCV tools that you have explored so far could be used to search an environment and stop a robot when it is looking directly at an object of interest.  All of the tools that are used in this node should be familiar to you by now, and you are now going to make a copy of this node and modify it to enhance its functionality.

1. The node is called `colour_search.py`, and it is located in the `src` folder of the `com2009_vision` package.  Copy this into the `src` folder of your own `vision_exercises` package by first ensuring that you are located in the desired destination folder:

        [TERMINAL 2] $ roscd vision_exercises/src

1. Then, copy the `colour_search.py` node using `cp` as follows:

        [TERMINAL 2] $ cp ~/catkin_ws/src/com2009_vision/src/colour_search.py ./

1. You'll also need to copy the `move_tb3.py` file across from the `com2009_vision` package too, as this is used by the `colour_search.py` node to make the robot move:

        [TERMINAL 2] $ cp ~/catkin_ws/src/com2009_vision/src/move_tb3.py ./

1. Open up the `colour_search.py` file in your IDE to view the content.  Have a look through it and see if you can make sense of how it works.  The overall structure should be fairly familiar to you by now: we have a Python class structure, a Subscriber with a callback function, a main loop where all the robot control takes place and a lot of the OpenCV tools that you have explored so far in this session.  Essentially this node functions as follows:
    1. The robot turns on the spot whilst obtaining images from its camera (by subscribing to the `/camera/rgb/image_raw` topic).
    1. Camera images are obtained and cropped, then a threshold is applied to the cropped images so as to detect the blue pillar in the simulated environment.
    1. If the robot can't see a blue pillar then it turns on the spot ***quickly***.
    1. Once detected, the centroid of the blue blob representing the pillar is calculated to obtain its current *location* in the robot's viewpoint.
    1. As soon as the blue pillar comes into view the robot starts to turn more ***slowly*** instead.
    1. The robot ***stops*** turning as soon as it determines that the pillar is situated directly in front of it, using the `cy` component of the blue blob centroid to determine this.
    1. The robot then ***waits*** for a while and then starts to turn again
    1. The whole process repeats until it finds the blue pillar once again.
1. Run the node as it is to see this in action.  Observe the messages that are printed to the terminal throughout execution.
1. **Your task** is to then modify the node so that it stops in front of *every coloured pillar* in the arena (there are four in total).  For this, you may need to use some of the methods that we have explored so far this week.
    1. You might first want to use some of the methods that we have used so far this week to obtain and analyse some images from your robot's camera:
        1. Use the `turtlebot3_teleop` node to manually move the robot, making it look at every coloured pillar in the arena individually.
        1. Run the `object_detection.py` node that you developed in the previous exercise to capture an image, crop it, save it to the filesystem and then feed this cropped image into the `image_colours.py` node from the `com2009_vision` package (as you did [earlier](#img_cols_node))
        1. Alternatively, you could use the `rqt_image_view` node to obtain some images and save these to your filesystem too.  **Note:** *If you chose this option, it might be better to capture images from the `/camera/rgb/image_raw/compressed` topic, to make the files more manageable and slightly quicker to analyse.*
        1. From the plot that is generated by the `image_colours.py` node, determine some appropriate HSV thresholds to apply for each coloured pillar in the arena.
    1. Once you have the right thresholds, then you can add these to your `colour_search.py` node so that it has the ability to detect *every* pillar in the same way that it currently detects the blue one.

#### Exercise 4: Line following

OK, time for something a bit more interesting now: *line following*!

1. Make sure that your `colour_search.py` node is no longer running now, and also close down the gazebo simulation that is currently active by entering `Ctrl+C` in **TERMINAL 1**.
1. In **TERMINAL 2** you should still be located in your `vision_exercises/src` directory, but if not then go there now:

        [TERMINAL 2] $ roscd vision_exercises/src

1. Then, perform the necessary steps to create a new empty Python file called `line_follower.py` and prepare it for execution.
1. Once that's done open up the empty file in the IDE.
1. Then, have a look at [the template Python code for this exercise](Week-6-Line-Follower), and be sure to read [the explainer](Week-6-Line-Follower#explainer) too.
1. Copy and paste this into your empty `line_follower.py` file and save it.
1. Now, in **TERMINAL 1** run a new simulation:

        [TERMINAL 1] $ roslaunch com2009_vision line_following.launch

    Your robot should be launched in an environment with a coloured track printed on the floor:

    <p align="center">
      <img src="figures/wk06/gz_line_following.png">
    </p>

1. In **TERMINAL 2**, run the `line_follower.py` node as it is (using `rosrun`) and see what happens... Not very impressive eh?!  That's where *you* come in!  There are a few issues with this that you will need to address:
    1. Firstly, you might want to have a look at the cropping that is currently being performed to hone in on a particular region of the robots viewpoint... does this look optimal?  Could it be improved?
    1. Next, how about the HSV thresholds that are being applied to detect the line colour, do these look right? Determine some appropriate HSV thresholds to apply using methods that you have used earlier in this session.
    1. The robot uses a proportional controller, which you will have learnt about in [Prof Moore's PID Control Lecture (Lecture 6)](https://staffwww.dcs.shef.ac.uk/people/R.K.Moore/campus_only/COM2009-3009/Lecture%20Recordings/COM2009-3009_L6_PID-Control.mp4).  Essentially, we specify a proportional gain (`kp`), and multiply this gain by a position error to obtain an angular velocity.  What happens if this calculation outputs an angular velocity that is excessive, or is larger than [the maximum angular velocity that our robot can achieve](Week-2#tb3_max_vels)?  Consider, therefore, doing some error checking on the `ang_vel` calculation output to ensure that any angular velocity commands are kept within some sensible limits before being published to the `/cmd_vel` topic.
    1. Recall from the PID Control Lecture that gains need to be *tuned* in order to be appropriate for a particular system.  Make adjustments to the proportional gain parameter (`kp`) until a sensible response is achieved and the robot follows the line effectively.
    1. The angular velocity is determined by considering the y coordinate of a colour blob centroid.  What happens in situations where the blob of colour can't be seen in the robot's field of vision though?  What influence would this have on the velocity commands that are published to the `/cmd_vel` topic? Consider a situation where the robot can't see the line to begin with... Try launching the robot in the arena using this `roslaunch` command instead and think about how you might approach this:

            [TERMINAL 1] $ roslaunch com2009_vision where_is_the_line.launch

    1. Finally, what happens when the robot reaches the finish line?  How could you add additional functionality to ensure that the robot stops when it reaches this point?  What features of the arena could you use to trigger this?

## Wrapping Up

In this week's session you have learnt how to use data from a robot's camera to extract further information about its environment.  The camera allows our robot to "see" and the information that we obtain from this device can allow us to build even more advanced robot control behaviours such as searching for objects, follow things or - conversely - moving away or avoiding them.  You have learnt how to do some basic tasks with OpenCV, but this is a huge and very capable library of computer vision tools, and we encourage you to explore this further yourselves to enhance some of the basic principles that we have shown you today.

### Saving your work

Remember to save the work you have done here today by run the `rosbackup` script in any idle WSL-ROS Terminal Instance *now*:

    $ rosbackup.sh


<p align="center">
  <strong>Navigating This Wiki:</strong><br />
  <a href="Week-5">&#8592; Week 5: ROS Actions</a>
</p>