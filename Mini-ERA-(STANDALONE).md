# Mini-ERA Standalone Version

**06/11 Status Update: Only DNN Object Detection is implemented**

Mini-ERA implements the following:

<img src="https://github.com/IBM/era/wiki/pictures/miniera.png">

* **DNN Object Detection:** This node is responsible on detecting and localizing objects in a given image. The node uses Tensorflow and its supported deep neural network architectures to detect, label, and localize 80 different object categories.  The performance and the accuracy of this node depends on the hardware platform as well as the choice of the detection architecture. The output of this node is a list of objects along with their bounding boxes in image coordinates.

* **Costmap 2D:** This node builds an occupancy grid around the robot. The size and the resolution of the grid is determined by the user. Each cell in the grid is labeled as free, occupied, or unknown. The occupancy grid, aka obstacle grid, is built for each 2D laser scan and published to the whole system.
* **Costmap Labeler:** This node projects the detected objects into the occupancy grid. The detected objects are segmented out in the depth image and transformed into the occupancy grid coordinates. The output of this node is an occupancy grid, aka detection grid, with each cell containing one of the 80 labels of the object categories.
* **Costmap Merger:** As its name suggests, this node merges the detection grid, and the obstacle grid into a single occupancy map. 


## Requirements

1. Google Protobuf: 
```
$ git clone https://github.com/protocolbuffers/protobuf.git
$ cd protobuf
$ git checkout v3.7.1
$ git submodule update --init --recursive
$ ./autogen.sh
$ ./configure
$ make
$ make check
$ sudo make install
$ sudo ldconfig # refresh shared library cache.
```

2. Tensorflow C++ API: 
```
$ git clone https://github.com/tensorflow/tensorflow.git
$ cd tensorflow
$ git checkout v1.13.1
$ ./configure
$ bazel build  //tensorflow:libtensorflow_cc.so
$ mkdir /usr/local/include/tf
$ cp -r bazel-genfiles/ /usr/local/include/tf/
$ cp -r tensorflow /usr/local/include/tf/
$ cp -r third_party /usr/local/include/tf/
$ cp -r bazel-bin/libtensorflow_cc.so /usr/local/lib/
$ cp -r bazel-bin/libtensorflow_framework.so /usr/local/lib/
$ sudo ldconfig # refresh shared library cache.
```

3. OpenCV 3 and Eigen 3


## Installation

```
$ git clone https://github.com/IBM/era.git
$ cd era/mini-era
$ mkdir build
$ cd build
$ cmake ..
$ make
```

you should now have an executable called `mini-era`

You can download a [sample video file](https://ibm.box.com/s/i0gtu0nai7lye9ogzai7wtbapd978186) and run it with the following command:
```
mini_era sample_video.mp4
```



