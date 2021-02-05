# Getting Started

***Please read this page in full before you attend your first online practical session.***

## Pre-requisites

Every version of ROS is tied to a particular version of the Ubuntu Operating System.  While it *is* possible to run ROS on other operating systems (including Windows), we have opted for Ubuntu for stability and reliability.  Throughout this course you will be working with "ROS Melodic Morenia" (or *ROS Melodic* for short) and Ubuntu 18.04 (Bionic Beaver).

You will therefore interact with ROS within a Linux operating system and so a basic level of understanding of how to use Linux would be useful.  We will also be programming robots using Python, and so a bit of background on how to use this programming language would also help too.

> **Note:** *ROS Melodic only (officially) supports Python 2, so we will be working with this version of Python for these labs.*

We therefore recommend that you have a look at the following free online courses which are tailored specifically to learning these two subjects with ROS in mind:
* [Linux for Robotics](https://www.theconstructsim.com/robotigniteacademy_learnros/ros-courses-library/linux-for-robotics/) ("Unit 2 - Linux Essentials" at least)
* [Python for Robotics](https://www.theconstructsim.com/robotigniteacademy_learnros/ros-courses-library/linux-for-robotics/) (This is geared towards Python 3, but most of the content is applicable to Python 2 as well)

## The WSL-ROS Environment

We will be working with Linux (Ubuntu 18.04) and ROS on the University Managed Desktops using the [Windows Subsystem for Linux (WSL)](https://docs.microsoft.com/en-us/windows/wsl/), which has been installed on a selection of University Computers.  WSL allows us to run a Linux environment from within Windows 10 via a lightweight virtual machine.  We will be working with the most up-to-date version of this: [WSL 2](https://docs.microsoft.com/en-us/windows/wsl/compare-versions).

WSL and the Ubuntu/ROS OS image have been installed on some (but not all) University computers, and you can access these remotely via the [University Remote Desktop Service](https://www.sheffield.ac.uk/it-services/remote/remote-desktop).

> **Pre-lab exercise:** *You will need to use your university account credentials to access this service and will also need to have multi-factor authentication (MFA) set up on your account. See [here](https://sites.google.com/sheffield.ac.uk/mfa/setting-up-mfa?pli=1) for more information on MFA.  **Make sure that you have done this before you attend the first practical session**.*

### Accessing a University Computer

#### During The Scheduled Lab Sessions

A virtual room of University Computers have been made available specifically for the COM2009/3009 practical sessions.  Follow the steps below during your [scheduled lab time](Home#labs) to access one of these computers.

<a name="rdp" />

* Find the scheduled COM2009/3009 calendar event in [myTimetable](https://cmisgonext.sheffield.ac.uk/Web/Timetable).  You should see that "Remote Desktop PC Room 1" has been allocated to us for each of these practical sessions.
* Click on the link in the myTimetable event, or click [here](https://www.sheffield.ac.uk/findapc/cmis/rdp1) to access this virtual computer room.
* You should see a long list of PCs.  Any that have a blue "Connect" button next to them are available to use.
* Click on the "Connect" button next to an available machine.  This will download a `.rdp` file to your computer.
* Once downloaded, double click on the `.rdp` file and log in to the PC using your university account credentials.  Look out for an MFA notification on your MFA-linked device. 
* Once you are logged into the remote machine follow the steps in the [Launching WSL](#run_wsl) Section below to launch the WSL-ROS environment for these practical sessions. 
* At the end of the session, close the RDP connection and then close the Remote Desktop Connection app on your own machine.

#### Outside of the Lab Sessions

The University Computers are also available for remote access outside of scheduled practical sessions.  These will generally be reserved for timetabled remote/face-to-face classes during the day, but should be available to access outside of the teaching timetable (i.e. weekdays between 6pm and 9am and all day during the weekends). To access these machines then go to the [Find a PC](https://www.sheffield.ac.uk/findapc/now) webpage, and locate [Virtual Classroom 1](https://www.sheffield.ac.uk/findapc/cmis/rdp1).  Select any available PC (with the blue "Connect" button next to it) and then follow the same procedure as [above](#rdp) to connect to it.

>**Note:** *Only the computers in this Virtual Classroom have been configured with WSL and the Ubuntu/ROS OS Image, so make sure you use this computer room only.*

> **Pre-lab exercise:** *Make sure that you can access a computer in Virtual Classroom 1 before you attend the first practical session.*

Once you are logged in to a remote machine, refer to the [Launching WSL](#run_wsl) Section below to get the WSL-ROS environment up and running.

<a name="support" />

#### Remote Access Support

> **Note:** *We (the COM2009/3009 teaching team) are **not** able to deal with issues relating to the University Remote Desktop Service!*

If you are facing any issues, then you can submit a support request to IT Services [here](https://shef.topdesk.net/tas/public/ssp/content/serviceflow?unid=f4699596e4c54a178c0e9d880bb1b0b4&from=b659b0ec-f904-43d0-9c0b-242d73d4da0f).  You can also [contact the IT Services Helpdesk](https://www.sheffield.ac.uk/it-services/support/help) for help and support (Monday-Friday between 8am-5pm).

If you are having issues related to the WSL-ROS Installation on the University Computers however, then please let us know.

<a name="run_wsl" />

### Launching WSL and the ROS Environment 

<a name="first_run" />

#### Accessing for the First Time

Click the Windows Start Menu button ![](figures/gs/win_start_button.png) and navigate to the WSL-ROS application shortcut in the application list, or just start typing "wsl-ros" and the shortcut should appear:

<a name="wsl_ros_shortcut" />

<p align="center">
  <img src="figures/gs/win_menu.png" >
</p>

If you are logging into a machine for the first time then you will be presented with the following screen:

<p align="center">
  <img width="700" height="366" src="figures/gs/wsl_first_time.png">
</p>

The Ubuntu/ROS OS image is now being installed to your user profile, which may take a couple of minutes to complete.  Once it's done, the *Windows Terminal* should automatically launch:

<p align="center">
  <img src="figures/gs/wt.png">
</p>

The tab that is opened when the Windows Terminal app launches is an *Ubuntu Terminal Instance*, giving us access to the Linux operating system that we have just installed.  This is the *WSL-ROS Environment* that we have created for you to work with for Lab Assignment 1.  The Ubuntu installation that you are now accessing already has ROS Melodic installed along with all the additional ROS & Linux packages that you may need to complete the COM2009/3009 practical work over the next six weeks.

<p align="center"><strong><em>You are all set up and ready to go!</em></strong></p>

#### Windows Terminal Settings

We will use the Windows Terminal as the primary way to interact with Ubuntu and ROS for these lab sessions, and we have therefore created a custom settings file to configure this appropriately for the WSL-ROS Environment.  If you have used the Windows Terminal before on a University Machine, or if you have used the WSL-ROS environment previously and have modified the settings file that we have provided, then you may be presented with the following prompt (sorry about the typo):

<p align="center">
  <img width="700" height="366" src="figures/gs/wt_overwrite.png">
</p>

Enter `Y` to use the settings file that we have provided and overwrite whatever was there previously (we recommend this, but be aware that any existing Windows Terminal settings that you may have configured previously will be deleted).  Alternatively, enter `N` to preserve your own settings, but note that your experience will then differ to that presented in this lab material, and some of the instructions that we have provided may no longer work for you.

<a name="wsl_return" />

#### Returning to or Re-Launching WSL-ROS

Be aware that the WSL-ROS Environment that you created [in the above step](#first_run) will only be preserved for a limited time-frame on the machine that you created it on!  **In general, any work that you do within this environment *will not be preserved* between sessions or across different University machines automatically**.  You will therefore have to re-build the installation at the beginning of every practical session, or whenever else you want to work with it.  You must therefore make sure that you follow the steps in [the section below](#backup_restore) to backup your work to your University U: Drive every time you finish working in the environment, and then restore it the next time you return (we'll remind you about this at the start and end of every practical session too). 

The WSL-ROS Environment *will* be preserved for a limited time-frame if you happen to log on to the same University machine within a few hours.  If this is the case, then ([on launching the WSL-ROS shortcut](#wsl_ros_shortcut)) you will be presented with the following message (another typo here, sorry!):

<p align="center" >
  <img width="700" height="366" src="figures/gs/wsl_resume.png">
</p>

Enter `Y` to continue where you left off earlier, or `N` to start from a fresh installation.

>**Note:** *If you select `N` then any work that you have created in the existing environment will be deleted! Always make sure you backup your work using the procedure outlined below!*

<a name="backup_restore" />

#### Backing up and Restoring Your Work

Every time you do any work in the WSL-ROS Environment it is *really important* that you run a backup script before you close it down and log out of the University Machine that you are working on.  To do so is very easy, simply run the command below from any WSL-ROS Terminal Instance:

    $ rosbackup.sh

This will create an archive of your [Linux Home Directory](#home_dir) and save it to your University U: Drive.  Remember, that [your work will not be preserved within the WSL-ROS Environment between sessions](#wsl_return) (unless you happen to log back in to the same computer again within a couple of hours).  As such, *whenever you launch the WSL-ROS Environment again*, simply run the following command to copy your work back again:

    $ rosrestore.sh

We'll remind you about this at the start and end of every practical session!    

### A Quick Introduction to the Linux Terminal

As explained earlier, you will be working extensively with the Linux Terminal for this work.  An idle terminal will look like this:

<p align="center" >
  <img src="figures/gs/linux_terminal.png">
</p>

Here, the presence of the `$` symbol indicates that the terminal is ready to accept a command. Text before the `$` symbol has two parts separated by the `:` symbol:
* Text to the left of the `:` tells us the name of the current user ("student" in this case) followed by the name of the computer that we are currently working on (also known as the "hostname").  The hostname will vary based on which University machine you happen to be logged into.

    <a name="home_dir" />
    
* Text to the right of the `:` tells us where in the Linux Filesystem we are currently located (`~` means *"The Home Directory"*, which is shorthand for the path: `/home/student/`).

If you don't see the `$` symbol, then this means that the terminal is actively running a command or process.  To stop any running process enter `Ctrl+C` simultaneously on your keyboard.

<p align="center">
  <strong>Navigating This Wiki:</strong><br />
  <a href="Home">&#8592; Welcome</a> |
  <a href="Week-1">Week 1: ROS and Linux Basics &#8594;</a>
</p>