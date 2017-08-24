This guide covers how to set of an Nvidia Jetson TK1 with the proper software and settings for use with the drone.

> **New Here?** If you are just getting started, it may be more helpful to start from the [[Building a Drone from Scratch|Building a Drone from Scratch]] guide.

## What we are installing

1. [Nvidia Jetpack 2.2](https://developer.nvidia.com/embedded/jetpack-2_2), which includes...
   - Linux for Tegra R21.4 for NVIDIA Jetson TK1.
   - Various useful software tools.
   - *Note*: Newer versions of Nvidia Jetpack should not be used because they will not be compatible with the Custom Grinch Kernel.
2. [Custom Grinch Kernel 21.3](https://devtalk.nvidia.com/default/topic/906018/-customkernel-the-grinch-21-3-4-for-jetson-tk1-developed/)
   * Used to make most external devices work out of the box.
3. [See3CAM_CU130](https://www.e-consystems.com/UltraHD-USB-Camera.asp) USB Camera drivers
4. [ROS Indigo](http://wiki.ros.org/NvidiaJetsonTK1)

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

1. Get a computer with Ubuntu 14.04 installed, as stated in the documentation. This will be your Host Computer.
   - Let me stress, there is no way around using a full installation of Ubuntu 14.04. I tried using a virtual machine, a Raspberry Pi, and a Linux Live CD/USB as a host platform before and all failed, and other Nvidia Jetson computers will also not work because they are ARM architecture, rather than x64 architecture. So, you need a x64 computer (i.e. any typical desktop or laptop) with a full Linux install on the hard drive.
     - People *have* reported success using Ubuntu 16.04, but it is not supported.
   - If you have an extra HDD partition, you can [install Ubuntu as dual-boot alongside Windows](https://www.lifewire.com/ultimate-windows-8-1-ubuntu-dual-boot-guide-2200654) using the 64 bit [Ubuntu 14.04 desktop image](http://releases.ubuntu.com/14.04/). Or if you have a fresh hard drive just follow [this Ubuntu 14.04 install guide](http://howtoubuntu.org/how-to-install-ubuntu-14-04-trusty-tahr).
2. On that computer, go to [this page on the Nvidia website](https://developer.nvidia.com/embedded/downloads?#?search=Jetpack%202.2), select Jetpack 2.2 (<u>not</u> 2.2.1), and click "Ubuntu (64-bit)" under "Downloads" to download Jetpack 2.2.
3. Follow [Jetpack install guide](http://docs.nvidia.com/jetpack-l4t/content/developertools/mobile/jetpack/l4t/3.1/jetpack_l4t_install.htm). Make sure you follow the steps for flashing the TK1 too.
4. Once the Jetpack install is done, connect the TK1 to a monitor and start it up.
   * Log in with password `ubuntu`.
5. Follow Jetson Hack's [Grinch Kernel installation guide](http://www.jetsonhacks.com/2015/05/26/install-grinch-kernel-for-l4t-21-3-on-nvidia-jetson-tk1/).
6. Install ROS by following [this guide](http://wiki.ros.org/NvidiaJetsonTK1) on the ROS Wiki.
7. Set up your ROS environment with [this guide](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment).
9. Get the [See3CAM_CU130](https://www.e-consystems.com/UltraHD-USB-Camera.asp) USB Camera working by following the notes below along with [this guide](https://www.e-consystems.com/Articles/Camera/USB-3-Camera-on-JetsonTK1-kit.asp).
   * Skip the "Prerequisites" section.
   * Skip the "Enabling HID support" section.
   * At the "Enabling USB 3.0 support" section, follow [this Jetson Hacks guide](http://www.jetsonhacks.com/2015/05/26/install-grinch-kernel-for-l4t-21-3-on-nvidia-jetson-tk1/) instead.
   * The "Improving performance of CPU" is optional.
   * Follow the "See3camguvcview" section to ensure the camera is working.
9. Make sure you have completed the additional steps from the [[Building a Drone from Scratch|Building a Drone from Scratch]] guide.