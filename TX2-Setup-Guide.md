In this guide, we will cover how to set up a TX2 with the proper software for the drone, including:
* Nvidia's flavor of the Ubuntu operating system
* ROS
* The camera drivers
* and more...

> **New Here?** If you are just getting started, it may be more helpful to start from the [[Building a Drone from Scratch|Building a Drone from Scratch]] guide.

## What we are installing

1. [Nvidia Jetpack 3.0](https://developer.nvidia.com/embedded/jetpack-3_0), which includes...
    * Linux for Tegra R27.1 for NVIDIA Jetson TX2.
    * Various useful software tools including NVIDIA Developer Tools, CUDA 8.0, OpenCV4Tegra 2.4, Multimedia API v27.1, and more.
    * *Note*: Newer versions of Nvidia Jetpack could be used, but have not been tested.
2. [Leopard Imaging IMX377](https://www.leopardimaging.com/LI-JETSON-KIT-IMX377CS-X.html) Camera Drivers

3. [ROS Kinetic](http://wiki.ros.org/kinetic)

## Installation Steps

> *Note: An Ubuntu host PC is required to run the JetPack installer. It can flash and update software on a target Jetson device, but it cannot not run directly on that device.*
>
> ------
>
> Host Platform Requirements:
>
> - Ubuntu Linux x64 (v14.04)
>
>   Note that a valid Internet connection and at least 10GB of disk space is needed for the complete installation of JetPack.

1.  Get a computer with Ubuntu 14.04 installed, as stated in the documentation. This will be your Host Computer.

    * Let me stress, there is no way around using a full installation of Ubuntu 14.04. I tried using a virtual machine, a Raspberry Pi, and a Linux Live CD/USB as a host platform before and all failed, and other Nvidia Jetson computers will also not work because they are ARM architecture, rather than x64 architecture. So, you need a x64 computer (i.e. any typical desktop or laptop) with a full Linux install on the hard drive.
      * People *have* reported success using Ubuntu 16.04, but it is not supported.
    * If you have an extra HDD partition, you can [install Ubuntu as dual-boot alongside Windows](https://www.lifewire.com/ultimate-windows-8-1-ubuntu-dual-boot-guide-2200654) using the 64 bit [Ubuntu 14.04 desktop image](http://releases.ubuntu.com/14.04/). Or if you have a fresh hard drive just follow [this Ubuntu 14.04 install guide](http://howtoubuntu.org/how-to-install-ubuntu-14-04-trusty-tahr).

2.  On your chosen Ubuntu computer, download [Nvidia Jetpack 3.0](https://developer.nvidia.com/embedded/jetpack-3_0)

3.  Continue by following the [Nvidia Jetpack install guide](http://docs.nvidia.com/jetpack-l4t/index.html#developertools/mobile/jetpack/l4t/3.0/jetpack_l4t_install.htm). This will accomplish all you need to get the TX2 running Linux.

4.  Once the Jetpack install is done, connect the TX2 to a monitor and start it up.

    * Log in with username `nvidia` and password `nvidia`.

5.  For good measure, we will fix [a few errors](https://chrisjean.com/fix-apt-get-update-the-following-signatures-couldnt-be-verified-because-the-public-key-is-not-available/) in `apt-get update` present in L4T R27.1:

    * Enter `sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 40976EAF437D05B5` in the terminal.
    * Enter `sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 3B4FE6ACC0B21F32` in the terminal.

6.  Install drivers for the Leopard Imaging IMX377. Go to [Leopard Imaging's IMX377 install guide for the TX2](https://www.dropbox.com/s/evg0jjf0l8f913c/IMX377_TX2_20170531.txt?dl=0) and follow it along with the matching notes below.

    * At the "Compile the driver patch" section...
      * Instead of following this section we can use the pre-built binaries. Go to the “Binaries” folder in the [Driver Patch folder](https://www.dropbox.com/sh/dl05gjag14cnbuc/AAAuCMnHfJWoRs0NMMGHkhPKa?dl=0) and download all the files within. These will be used later.
    * At the "Setup the driver on TX2" section...
      * Skip step \#1  (aka don't flash L4T OS R27.1). Jetpack already installed this on the TX2.
      * Make sure the camera is connected to the “MIPI CH1” socket on the camera board, or else `nvgstcapture` won't work.
    * At the "Setup Argus software" section...
      * Skip step \#7, CUDA 8.0 is already installed by Jetpack.
      * After using `tar` in step \#8, make sure you move the Argus folder to your home folder, otherwise you may be accidentally installing it in the download folder.

7.  Install ROS according to [this JetsonHacks guide](http://www.jetsonhacks.com/2017/03/27/robot-operating-system-ros-nvidia-jetson-tx2/), with notes below.

    * You can download the files by

      ```shell
      git clone https://github.com/jetsonhacks/installROSTX2.git
      ```

    * Edit the file `installROS.sh` and change the line
      ```
      sudo apt-get install ros-kinetic-ros-base -y
      ```
      to 
      ```
      sudo apt-get install ros-kinetic-desktop-full -y
      ```
      This will ensure the TX2 has all of ROS's nice simulation and visualization tools, if needed.

    * Run `./installROSTX2` to install ROS.

    * Run `./setupCatkinWorkspace.sh ros_ws` to create the ROS workspace.

8.  Get the Leopard Imaging IMX377 camera working in ROS.

    * To get the IMX377 camera working in ROS, it is easiest to install the `jetson_csi_cam` ROS package. Just follow the steps on the `jetson_csi_cam` [GitHub page](https://github.com/peter-moran/jetson_csi_cam) and the camera should be up and running.

9. Make sure you have completed the additional steps from the [[Building a Drone from Scratch|Building a Drone from Scratch]] guide.