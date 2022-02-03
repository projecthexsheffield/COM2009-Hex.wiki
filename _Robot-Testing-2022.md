# Robot Testing - February 2022

Record test results in [this spreadsheet](https://docs.google.com/spreadsheets/d/1lxb8Q0vEqwWydSB4tygUq3o2HtWMupaGHLl2lwKuK_E/edit?usp=sharing) (Tab: "Waffle", Columns: "N" and "O").

## Procedure

1. Grab a robot, put a battery in it and power it up.
1. Grab a *robot laptop* and turn it on.
1. Set it in [*'Waffle Mode'*](Real-Robot-Labs#waffle_mode), [*'Real-Robot Mode'*](Real-Robot-Labs#robot_mode) and [pair it to the robot you are about to test](Real-Robot-Labs#pairing).
1. [Connect to the DIA-LAB WiFi network](Real-Robot-Labs#dialab).
1. Open a terminal on the laptop (**TERMINAL 1**) and log into the robot using `ssh`:

        [TERMINAL 1]: ssh robot@dia-waffleX

    ... replacing `X` with the number of the robot that you are about to test. Enter the password when requested (ask Tom for this).

1. Then, launch `tmux`:

        [TERMINAL 1]: tmux

    We'll now refer to this as **TERMINAL 1: TMUX 0**.

1. Run the following command:

        [TERMINAL 1: TMUX 0]: echo "$(hostname)" > ~/.tb3_tools/dia_laptop

1. Re-source the environment!

        [TERMINAL 1: TMUX 0]: src

1. Then, launch ROS on the robot:

        [TERMINAL 1: TMUX 0]: tb3_bringup

1. Open a new terminal on the robot with tmux using `Ctrl+B`,`C` keyboard combination, we'll call this one **TERMINAL 1: TMUX 1**.

1. In this one, launch the camera nodes on the robot:

        [TERMINAL 1: TMUX 1]: tb3_camera

1. Open a new terminal instance on the laptop (**TERMINAL 2**) and run:

        [TERMINAL 2]: rqt_image_view
    
    Verify that you can see the live camera stream on the `/camera/color/image_raw` topic.

1. In a new laptop terminal instance (**TERMINAL 3**), launch the 'remote bringup':

        [TERMINAL 3]: tb3_bringup

1. Then, open another laptop terminal (**TERMINAL 4**) and launch RViz:

        [TERMINAL 4]: tb3_rviz

    Verify that RViz launches, a model of the robot is loaded and the real-time LiDAR data is visible.

1. Close down RViz with a `Ctrl+C` in **TERMINAL 4**, and the remote bringup with a `Ctrl+C` in **TERMINAL 3**. 

1. Launch SLAM:

        [TERMINAL 3]: tb3_slam

    Verify that a RViz launches, a render of the robot is visible, the real-time LiDAR data is there and a map starts being populated.

1. In **TERMINAL 4**, launch the teleop node:

        [TERMINAL 4]: tb3_teleop

    Verify that the robot can be driven around on the floor.

1. **Testing complete.** Close down all active processes with a `Ctrl+C` in every active terminal. Then, from either of the `tmux` tabs enter the folllowing command to shut down the robot:

        [TERMINAL 1: TMUX #]: off

    ... enter the password when prompted.

1. Turn off the robot via the power switch on the front.