<p align="center"><strong><em>Please read this page in full before you do anything else!</em></strong></p>

## Introduction

Throughout this course you will be working with the most up-to-date version of ROS1: [ROS Noetic Ninjemys](http://wiki.ros.org/noetic) (or *"ROS Noetic"* for short). Every version of ROS is tied to a particular version of [the Ubuntu Operating System](https://ubuntu.com/). While it's possible to run ROS on other operating systems (including Windows), we have opted for Ubuntu for stability, reliability and ease! ROS Noetic runs on [Ubuntu 20.04 (Focal Fossa)](https://wiki.ubuntu.com/FocalFossa/ReleaseNotes).

You will therefore interact with ROS using *Linux* and so a basic understanding of how to use Linux would be useful. We will also be programming robots using *Python*, and so a bit of background on how to use this programming language would also help too.

We therefore recommend that you have a look at the following free online courses from *the Construct*, which are tailored specifically to learning these two subjects with ROS in mind:
* [Linux for Robotics](https://www.theconstructsim.com/robotigniteacademy_learnros/ros-courses-library/linux-for-robotics/) (up to "Unit 2 - Linux Essentials" at least).
* [Python for Robotics](https://www.theconstructsim.com/robotigniteacademy_learnros/ros-courses-library/python-robotics/).

## The WSL-ROS Environment

For this course we have created a custom ROS and Ubuntu 20.04 environment which runs as a virtual machine on Windows, using the [Windows Subsystem for Linux (WSL)](https://docs.microsoft.com/en-us/windows/wsl/). Throughout this Wiki we refer to this as the "WSL-ROS Environment" or **"WSL-ROS"**.

WSL-ROS is installed on all of the University of Sheffield Managed Desktop Computers located in Computer Rooms 1, 2 & 3 of the Diamond. You can also access this on *some* remote-access machines available via the [University Remote Desktop Service](https://students.sheffield.ac.uk/it-services/remote-study/desktop). See the [Remote Access Section](#rdp) for more details on how to access WSL-ROS remotely.

Each time you launch WSL-ROS on an applicable University Machine the WSL-ROS environment will be installed from a *custom OS image* that we have created, which contains the Ubuntu 20.04 operating system, ROS and all the additional ROS packages that you will need for this lab course. The environment that you install will only remain on the machine that you install it on for a limited time, and will also not be preserved across different computers that you may log into. It is therefore essential that you back up your work every time you use the WSL-ROS environment, using [some tools that we have created to back up your data to your University U: Drive](#wsl_return).

<a name="run_wsl" />

<a name="first_run" />

### Launching the WSL-ROS Environment for the first time

Click the Windows Start Menu button ![](figures/gs/win_start_button.png), start typing `"wsl-ros"` and click on the application shortcut that should then appear in the list:

<a name="wsl_ros_shortcut" />

<p align="center">
  <img src="figures/gs/win_menu.png" >
</p>

You will be presented with the following screen:

<p align="center">
  <img width="700" height="366" src="figures/gs/wsl_first_time.png">
</p>

WSL-ROS is now being installed from the custom OS image, which may take a couple of minutes to complete.  Once it's done, the *Windows Terminal* should automatically launch:

<p align="center">
  <img src="figures/gs/wt_welcome.png">
</p>

The tab that is opened when the Windows Terminal app launches is an *Ubuntu Terminal Instance*, giving us access to the Ubuntu 20.04 operating system that we have just installed. This is the *WSL-ROS Environment* that we have created for this lab course!

<p align="center"><strong><em>You are all set up and ready to go!</em></strong></p>

### Windows Terminal Settings

We will use [the Windows Terminal](https://devblogs.microsoft.com/commandline/introducing-windows-terminal/) to interact with Ubuntu and ROS for this lab course, and we have created a custom settings file to configure this appropriately for the WSL-ROS Environment. If you have used the Windows Terminal before on a University Machine, or if you have used the WSL-ROS environment previously and have modified the settings file that we have provided, then you will be presented with the following prompt:

<p align="center">
  <img width="700" height="366" src="figures/gs/wt_overwrite.png">
</p>

Enter `Y` to use the settings file that we have provided and overwrite whatever was there previously (we recommend this, but be aware that any existing Windows Terminal settings that you may have configured previously will be deleted).  Alternatively, enter `N` to preserve your own settings, but note that your experience will then differ to that presented throughout this Wiki and some of the instructions may no longer work in the same way.

<a name="wsl_return" />

### Returning to or Re-Launching WSL-ROS

As discussed above, the WSL-ROS Environment that you created [in the above step](#first_run) will only be preserved for a limited time on the machine that you installed it on! In general, *any work that you do within this environment **will not be preserved** between sessions or across different University machines automatically*.  You will therefore have to re-install the environment at the beginning of each practical session, or whenever else you need to work with it. You must therefore make sure that you follow [the steps below](#backup_restore) to backup your work to your University U: Drive every time you finish working in the environment, so that you can then restore it the next time you return (we'll remind you about this at the start and end of every practical session too). 

The WSL-ROS Environment *will* be preserved for a limited time if you happen to log on to the same University machine within a few hours. If this is the case, then ([on launching WSL-ROS](#wsl_ros_shortcut)) you will be presented with the following message:

<p align="center" >
  <img width="700" height="366" src="figures/gs/wsl_resume.png">
</p>

Enter `Y` to continue where you left things previously, or `N` to start from a fresh installation.

>**Note:** *If you select `N` then any work that you have created in the existing environment will be deleted! Always make sure you backup your work using the procedure outlined below!*

<a name="backup_restore" />

Every time you do any work in the WSL-ROS Environment it's *really important* that you run a backup script before you close it down and log out of the University Machine that you are working on.  To do so is very easy, simply run the command below from any WSL-ROS Terminal Instance:

    wsl_ros rosbackup

This will create an archive of your [Linux Home Directory](#home_dir) and save it to your University U: Drive. Remember, that your work ***will not be preserved within the WSL-ROS Environment between sessions*** (unless you happen to log back in to the same computer again within a couple of hours). As such, whenever you launch a *fresh* WSL-ROS Environment again, simply run the following command to restore your work to it:

    wsl_ros restore

To make things a little easier, when you launch a fresh WSL-ROS Environment the system will check to see if a backup file already exists from a previous session. If it does, then the system will ask you if you want to restore it straight away:

<p align="center">
  <img src="figures/gs/wt_restore_prompt.png">
</p>

Enter `Y` to restore your data from your backup file, or `N` to leave the backup file alone and work from fresh (where none of your previous work will be available in the environment). 

## A Quick Introduction to the Linux Terminal

As explained earlier, you will be working extensively with the Linux Terminal throughout this lab course. An idle WSL-ROS terminal instance will look like this:

<p align="center" >
  <img src="figures/gs/linux_terminal.png">
</p>

Here, the presence of the `$` symbol indicates that the terminal is ready to accept a command. Text before the `$` symbol has two parts separated by the `:` symbol:
* Text to the left of the `:` tells us the name of the Linux user ("student" in this case) followed by the WSL-ROS version that you are working with.

    <a name="home_dir" />
    
* Text to the right of the `:` tells us where in the Linux Filesystem we are currently located (`~` means *"The Home Directory"*, which is shorthand for the path: `/home/student/`).

If you don't see the `$` symbol, then this means that the terminal is actively running a command or process. To stop any running process enter `Ctrl+C` simultaneously on your keyboard.

<a name="vscode" />

## Configuring Visual Studio Code

*Visual Studio Code* should be installed on all of the University of Sheffield Managed Desktop Computers in the Diamond Building. This is a great *Integrated Development Environment (IDE)* that will help us with all the Python programming that we will do throughout this course. It's important that it is set up correctly though, in order for it to work properly for what we will be doing. Essentially, we need to make sure that an additional extension is installed, so follow the steps below ***now*** to get this up and running ***before you start on any of the lab material***! 

1. With the WSL-ROS environment up and running, enter the following in the terminal to launch VS Code:

        code ~

1. Once VS Code launches, you may be presented with a popup like the one below:

    <p align="center">
      <img width=800 src="figures/gs/vscode_trust_dialog1.png">
    </p>

    Click the checkbox and then click the blue "Yes, I trust the authors" button.

1. In the left-hand toolbar click the "Extensions" icon (or use the `Ctrl+Shift+X` keyboard shortcut):

    <p align="center">
      <img width=600 src="figures/gs/vscode_extensions_icon.png" >
    </p>

1. In the search bar (where is says "Search Extensions in Marketplace") type `"remote"`, find the "Remote - WSL" extension in the list and then click the blue "Install" button next to it:

    <p align="center">
      <img width=600 src="figures/gs/vscode_remotewsl_install.png" >
    </p>

    Once installed, you should see a page similar to the one below (it should state that "This extension is enabled globally"):

    <p align="center">
      <img width=600 src="figures/gs/vscode_remotewsl_installed.png" >
    </p>

1. Now, close down Visual Studio Code and launch it again by typing `code ~` in the terminal as you did before. You should be presented with a trust popup again, which should now list the directory in question as: `/home/student [WSL: WSL-ROS]`. 

    <p align="center">
      <img src="figures/gs/vscode_trust_dialog2.png">
    </p>

    Once again, tick the check box and click on the blue "Yes, I trust the authors" button.

    <a name="remote_wsl" />

1. The Remote-WSL extension has now been enabled, and you should ensure that this is always the case, every time you launch VS Code from a WSL-ROS terminal instance. To confirm that the extension is running, a green box should be visible in the bottom-left-hand corner of the application window, as shown below:

    <p align="center">
      <img src="figures/gs/vscode_remotewsl_enabled.png"><br />
      <strong><em>Make sure that this is always the case!</em></strong>
    </p>

1. You can close VS Code down again now, we'll launch it again as soon as we need it on the Week 1 page.

<a name="rdp" />

## Accessing the WSL-ROS Environment Remotely

The WSL-ROS environment is also available remotely on some University machines via the [University Remote Desktop Service](https://students.sheffield.ac.uk/it-services/remote-study/desktop).

> **Note:** *You will need to use your university account credentials to access this service and will also need to have multi-factor authentication (MFA) set up on your account. [See here for more information on how to set up MFA on your University Account](https://sites.google.com/sheffield.ac.uk/mfa/setting-up-mfa?pli=1).*

* The environment has been installed on all the machines in Virtual Classroom 1, which can be accessed [here](https://www.sheffield.ac.uk/findapc/cmis/rdp1) (University of Sheffield sign-in required).
* From here, you should see a long list of PCs. Any that have a blue "Connect" button next to them are available to use.
* Click on the "Connect" button next to an available machine.  This will download a `.rdp` file to your computer.
* Once downloaded, double click on the `.rdp` file and log in to the PC using your university account credentials. ***Look out for an MFA notification on your MFA-linked device.***
* Once you are logged into the remote machine follow the steps in the [Launching WSL Section](#run_wsl) to launch the WSL-ROS environment. 
* When you are finished, close the RDP connection and then close the Remote Desktop app on your own machine.

>**Note:** *Only the computers in **Virtual Classroom 1** have the WSL-ROS environment installed, so make sure you only use this room if you want to work on this remotely.*

<a name="support" />

### Remote Access Support

> **Note:** *We (the COM2009/3009 teaching team) are **not** able to deal with issues relating to the University Remote Desktop Service!*

If you are facing any issues then you should have a look at [this IT Services support page](https://shef.topdesk.net/tas/public/ssp/content/detail/knowledgeitem?unid=582bb43de02043e4b8bf0ed1b7edcf18&origin=searchResults&decorate=false). You can also [contact the IT Services Helpdesk](https://www.sheffield.ac.uk/it-services/support/help) for help and support (Monday-Friday between 8am-5pm).

If you are having issues related to WSL-ROS however, then please let us know.

<p align="center">
  <strong>Navigating This Wiki:</strong><br />
  <a href="Home">&#8592; Welcome</a> |
  <a href="Week-1">Week 1: ROS and Linux Basics &#8594;</a>
</p>