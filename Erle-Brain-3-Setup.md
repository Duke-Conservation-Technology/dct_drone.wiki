This guide will show you how to set up a new Erle Brain 3 with the right software and settings for use with the drone.

## What are we installing?

We will be installing one of the Linux Debian operating images for the Erle Brain 3, depending on your setup. Erle Robotics keeps a [list of release versions](http://docs.erlerobotics.com/brains/os_images/debian) that you can browse and request from.

- **For use with the TK1**: Erle Robotics `escarlata` OS image is required.
  - Unfortunately Erle Robotics does not make this available by request anymore, so this may be hard to obtain.
- **For use with the TX2**:  The latest Erle Robotics `frambuesa` OS image should be used.

## Steps

1. Obtain the appropriate Erle Robotics OS image depending on if you are using the TK1 or TX2.

   * **For use with the TK1**: Some version of Erle Robotics `escarlata` OS image is required in order to run ROS Indigo (required by the TK1's limit to Ubuntu 14.04), but `PXFmini-RaspberryPi3-escarlata-23-11-2016.img` is recommended.
     - Unfortunately Erle Robotics does not make this available by request anymore, so this may be hard to obtain. It may also be possible to install [ROS Indigo on Frambuesa](http://forum.erlerobotics.com/t/ros-indigo-on-frambuesa/3100), which is available, but this would defeat the purpose of the Erle Brain as you are essentially installing ROS for a plain Raspberry Pi from scratch.
   * **For use with the TX2**:  The latest Erle Robotics `frambuesa` OS image should be used in order to run ROS Kinetic.

2. Flash your image to a micro SD card.

3. Put the micro SD in the Erle Brain, connect the Erle Brain to a monitor and power cord, and turn it on.

4. Fix some of the settings.

   * Run `sudo raspi config`.
   * Run everything under `4 - Internalization options`, especially the keyboard options.
   * In `8 - Advanced options`->`A4 SSH`, enable SSH.

5. Fix networking and Wifi.
   * First, we'll do some sanity checks to make sure we’re good to go.
     1. Your laptop should see a Wifi network called `erle-robotics-escarlata` or `erle-robotics-frambuesa`. If so, good!
     2. On the Erle you can run `ifconfig` to see the different networks it is connected to. There will be `eth0` (the ethernet jack), `eth0:0` (a virtual network/NIC that is dedicated to Mavros as required), `wlan0` (the internal Raspi Wifi, which is not used if you have the long range Wifi dongle), and `wlan1` ( the external Wifi dongle).
   * Now that we've checked that, we connect together `wlan1` and `eth0` so they appear as a single network (aka we make Raspi able to run a server over Wifi an ethernet).
     1. First, we need to get the Erle Brain on the internet to download some stuff. The easiest way to do this is to simply connect an ethernet cord.
     2. Check you have internet connection by running `ping google.com`, which should print out some “packets” if we’re connected. This is good to check every once and awhile if you have a bad connection.

     3. Now we setup a bridge between `eth0` and `wlan1` that runs a DHCP server.
        * Run `sudo apt-get install bridge-utils`
        * Edit `/etc/network/interfaces` and `/etc/dnsmasq.conf` to look like [these files](https://gist.github.com/peter-moran/d46217e19cc797b8916c0444a4be0e8a). This will enable bridging and configure it to run a DNS server on that bridge.
     4. Restarting the Erle Brain and connect to the `erle-robotics-escarlata` or `erle-robotics-frambuesa`  Wifi network using the default password `holaerle`. You should then be able to ping the Erle Brain at `10.0.0.1` over the Wifi connection or ethernet (ie `ping 10.0.0.1`), meaning they are connected on the same network. You are also able to SSH into the Erle Brain via this ip.

6. Set up ROS networking so that the Erle Brain acts as the ROS master and any computer running ROS  and connected on the Erle Brain's network will know how to find it.
  * On Erle Brain...
    * Open the file `/etc/profile` and add the following lines to the bottom.
      ```
      export ROS_MASTER_URI=http://erle-brain-2:11311
      export ROS_IP=10.0.0.1
      ```

  * On any other machine connecting to the Erle Brain (e.g. the TX2, TK1, laptops, virtual machines)...
    * Open the file `/etc/profile` and add the following lines to the bottom.
      ```
      export ROS_MASTER_URI=http://erle-brain-2:11311
      export ROS_IP=`ifconfig eth0 | grep "inet addr" | cut -d ':' -f 2 | cut -d ' ' -f 1`
      ```

      **NOTE**: `eth0` will need to be change whatever interface is being used to connect to the Erle Brain network. For example, when using Wifi you should change `eth0` to `wlan0`. Alternatively, if you know this computer's ip will be static, you can just set `ROS_IP` to that static ip.

    * Open the file `/etc/hosts` and add a the following line to the bottom.

      ```
      10.0.0.1 erle-brain-2 
      ```

Now your Erle Brain 3 should be all set to use with the Animal Tracking drone.