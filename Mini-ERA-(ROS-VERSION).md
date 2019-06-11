# Mini-ERA w/ ROS

Mini-ERA consist of DNN based object detection and labeled occupancy grid creation. 

## Installation

Mini-ERA is in era_gazebo package. You can download it [here](https://github.com/IBM/era_gazebo)

In addition to ERA's requirements Mini-ERA requires tensorflow and tensorflow detection models.

You can find installation instructions in 
- [Here for tensorflow](https://www.tensorflow.org/install/pip) IF you have a CUDA capable GPU, installing tensorflow-gpu will make the detection much faster.
- We use some helper functions of tensorflow models. Clone [detection models](https://github.com/tensorflow/models.git) and place them in your computer (Remember the folder where you put them).
- Download the object detection model that you would like to use. By default we use [ssd_mobilenet_v1_coco](http://download.tensorflow.org/models/object_detection/ssd_mobilenet_v1_coco_2018_01_28.tar.gz). Download the model that you want to use from the [detection zoo](https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/detection_model_zoo.md). 
- Extract the object detection model into `era_gazebo/models` folder
- Download the [bagfile](https://ibm.box.com/s/kb5iritl7ljwrdo9e6c512air7vlter8) and place it in `era_gazebo/bagfiles` folder

# Setting up the system
- You need to edit `object_detection.launch` file in `era_gazebo/launch`
- Change the model_zoo_path to point out the correct tensorflow models folder.
- Change the model to point out the correct `frozen_inference_graph.pb` file in the models folder.


## Running the system

For now two launch files take care of running the system:

I recommend opening 3 separate terminal windows, and run the following commands:

### Terminal 1:
`roslaunch era_gazebo object_detection.launch`
### Terminal 2
`roslaunch era_gazebo occupancy_grid_labeler.launch`
### Terminal 3
```
roscd era_gazebo/bagfiles
rosbag play 2019-05-30-14-22-23.bag --clock 
```

The output of the system is `/og_labeler/out_grid`, an occupancy grid. You can open up another terminal and run rviz to visualize the output.
