**This guide is the starting point for making your own animal tracking drone**. It will cover *everything* you need to get
the code from this repository running:

- What setup guides to follow for your specific setup
- How to install this repository
- How to install the dependencies for this repository

------

# **Install Steps**

> **A note on hardware:** There are a few different hardware flavors for the DCT drone, with more changes expected in the future. Make sure to follow the correct guide for your hardware. The `README.md`in the project repository explains the differences between hardware versions.

## Things you will need

- An Nvidia Jetson TX2 or TK1, which all of the code from this repository will run on.
- A drone using the Erle Brain 3 flight controller.

## 1. Setting up your Nvidia Jetson

1. Set up your TX2 or TK1 Computing Board using either of the following guides.

   - [[TX2 Setup Guide|TX2 Setup Guide]]
   - [[TK1 Setup Guide|TK1 Setup Guide]]

2. Install [ar\_track\_alvar](http://wiki.ros.org/ar_track_alvar) by:

   - On ROS Kinetic machines (TX2), running:

     ```
     sudo apt-get install ros-kinetic-ar-track-alvar
     ```

   - On ROS Indigo machines (TK1), running:

     ```
     sudo apt-get install ros-indigo-ar-track-alvar
     ```

3. Install this repository into your `catkin_workspace` by running:

   ```
   cd ~/catkin_workspace/src
   git clone https://github.com/Duke-Conservation-Technology/dct_drone.git
   cd ~/catkin_ws
   catkin_make
   source ~/.bashrc
   ```

## 2. Setting up your drone hardware

Your drone hardware may use the Erle Brain 3 as its flight controller. In the future, Pixhawk based drones may be accepted too.

### Drones with Erle Brain 3 flight controller

1. Assemble together your Erle Brain 3 based drone (e.g. the [Erle-Copter](http://erlerobotics.com/blog/erle-copter/), [Erle-Hexacopter](https://erlerobotics.com/blog/product/erle-hexacopter/), or a drone of your own design that uses the Earl Brain as a flight controller). Don't worry about setting up software yet.
2. Follow the [[Erle Brain 3 Setup Guide|Erle Brain 3 Setup Guide]].

### Drones with Pixhawk flight controller

[TODO](https://github.com/Duke-Conservation-Technology/dct_drone/issues/1)! We have yet to remove the Erle, so no guide exists yet.