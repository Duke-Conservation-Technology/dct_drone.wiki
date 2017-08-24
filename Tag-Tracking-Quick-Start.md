This guide will show you how to try out some example code for tracking tags in ROS on the animal tracking drone setup.

## Setup

This guide was tested on the Nvidia Jetson TX2 using ROS Kinetic, but it can easily be used for other devices.

All you will need is:

* A ROS installation
* The ROS package `dct_drone` (this repository!)
* The ROS package `ar_track_alvar`
  * Get it with `sudo apt-get install ros-kinetic-ar-track-alvar`
* A printout of `ar_track_alvar`'s `tag_0`, included below and in the repository.

![tag_0](https://raw.githubusercontent.com/peter-moran/dct_drone/master/tag_images/MarkerData_0.png)

## Steps

> **TL;DR**
>
> 1. Turn on your calibrated camera and make sure it is publishing to ROS.
> 2. Run `roslaunch dct_drone ar_track_test.launch` while correcting for any of the default argument values such as `marker_size` or `camera_name`.
> 3. Open `rviz` and add the Camera, Marker, and TF visualizations to view the camera video superimposed by the tag detections.
>
> If you'd rather learn more, read on.

### 1. Get your camera running

This will be done differently on each device, depending on your camera. On the TX2 we use the package `jetson_csi_cam`, which explains how to get the camera running [over here](https://github.com/peter-moran/jetson_csi_cam#usage).

#### Check you have the right video stream

In all cases, you should end up with an image topic along the lines of `/<camera_name>/image_raw`. We'll call this your camera topic.

If you would like to check a list of all published ROS topics and look for your camera topic, run `rostopic list`. To view the camera topic's video, run `rqt_image_view`.

#### Camera Calibration

You camera will need to be calibrated. To check that your camera is calibrated, make sure it is running then run `rostopic echo /<camera_name>/camera_info`, which will print out various details about your camera. If `D` is set to a list of non-zero values, your camera is already calibrated.

If your camera is not calibrated and you are using the `jetson_csi_cam` package, read [this part of their guide](https://github.com/peter-moran/jetson_csi_cam#camera-calibration) to get it calibrated. For other cameras, consult its documentation or follow the [monocular camera calibration guide](http://wiki.ros.org/camera_calibration/Tutorials/MonocularCalibration) on the ROS wiki.

### 2. Running the camera tracking code

With your camera set up, all you need to do is measure the size of the `tag_0` marker you printed out and then run:

```
roslaunch dct_drone ar_track_test.launch marker_size:=<size_in_cm> camera_name:=<camera_name>
```

When using `jetson_csi_cam`  with a 16.5 cm tag this would be:

```
roslaunch dct_drone ar_track_test.launch marker_size:=16.5 camera_name:=csi_cam
```

**Warning:** `ar_track_test.launch` does have default values for all the arguments. If you don't update them to be correct, `roslaunch` may fail or even if it does work, the data (such as distances to tags) may be incorrect.

### 3. Viewing the data

Launch `rviz` by entering `rviz` in the command line.

In the `Displays` there is an `Add` button at the bottom left. Clicking on this opens a `Creat visualization` window, which will let us to see the video feed and the identified tags superimposed on it. To do so:

1. Click `Add`, change to the `By topic` tab, click on `Camera`, and then `Ok`. 
2. Click `Add`, change to the `By topic` tab, click on `Marker`, and then `Ok`. 
3. Click `Add`, stay on the `By display type` tab, click on `TF`, and then `Ok`. 

After that, feel free to walk around with the `tag_0` you printed out and see how well the camera can detect it!

## Video Example
Here's an [example video](https://drive.google.com/file/d/0B2nWdaU6KVztd3FKZ2s0NW5SSmc/view) of what it looks like to run all the code and visualize it on the TX2 (click the image to go to the video).

<a href="https://drive.google.com/file/d/0B2nWdaU6KVztd3FKZ2s0NW5SSmc/view" target="_blank">
<img src="https://lh6.googleusercontent.com/HeDwvdk8dmY5p3U1FikvyyCC8ytMQIDW7PInDb48V-mgVYV-gyClD_fxZzHNbffriu7uzIHx2nBDdfk=w1920-h1080-n-k-rw" alt="Video Link" width="600"></a>