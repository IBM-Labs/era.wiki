# Mini-ERA w/ ROS

Mini-ERA consist of DNN based object detection and labeled occupancy grid creation. 

## Installation

In addition to ERA's requirements Mini-ERA requires tensorflow and tensorflow detection models.

You can find installation instructions in 
- [Here for tensorflow](https://www.tensorflow.org/install/pip) IF you have a CUDA capable GPU, installing tensorflow-gpu will make the detection much faster.
- We use some helper functions of tensorflow models. Clone [detection models](https://github.com/tensorflow/models.git) and place them in your computer (Remember the folder where you put them).
- Download the object detection model that you would like to use. By default we use [ssd_mobilenet_v1_coco](http://download.tensorflow.org/models/object_detection/ssd_mobilenet_v1_coco_2018_01_28.tar.gz). Download the model that you want to use from the [detection zoo](https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/detection_model_zoo.md). 
- Extract the object detection model into `era_gazebo/models` folder

# Setting up the system
- You need to edit `object_detection.launch` file in `era_gazebo/launch`
- Change the model_zoo_path to point out the correct tensorflow models folder.
- Change the model to point out the correct `frozen_inference_graph.pb` file in the models folder.


## Running the system

For now two launch files take care of running the system:

``` 
roslaunch era_gazebo object_detection.launch
roslaunch era_gazebo occupancy_grid_labeler.launch
```
The system expects following topics:
* `/camera/color/image_raw` :color image
* `/camera/aligned_depth_to_color/image_raw` : depth image with pixels properly aligned with the color image
* `/camera/aligned_depth_to_color/camera_info` : associated camera info

The output of the system is `/og_labeler/out_grid`, an occupancy grid.
