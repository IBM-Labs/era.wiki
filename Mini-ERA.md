# Mini-ERA w/ ROS

Mini-ERA consist of DNN based object detection and occupancy grid creation. 

## Installation

In addition to ERA's requirements Mini-ERA requires tensorflow and tensorflow detection models.

You can find installation instructions in 
- [Here for tensorflow](https://www.tensorflow.org/install/pip)
- [Here for detection models](https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/detection_model_zoo.md)

## Running the system

For now two launch files take care of running the system:

``` 
roslaunch era_gazebo object_detection.launch
roslaunch era_gazebo occupancy_grid.launch
```
The system expects following topics:
* `/camera/color/image_raw` :color image
* `/camera/aligned_depth_to_color/image_raw` : depth image with pixels properly aligned with the color image
* `/camera/aligned_depth_to_color/camera_info` : associated camera info

The output of the system is `/occ_node/out_grid`, an occupancy grid.
