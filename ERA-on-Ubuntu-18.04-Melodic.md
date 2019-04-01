# Meta Package for the EPOCHS Reference Application (ERA) on Ubuntu 18.04 using ROS Melodic

This is the package to get if you want to install ERA. The rosinstall script will fetch the necessary packages in the catkin workspace.
This version is used to install the ERA application on Ubuntu 2018.04 LTS using ROW Melodic (rather than the former, "native" 2016.04 LTS using ROS Kinetic version of these instructions).

## Requirements

ERA requires:
 - Ubuntu 18.04
 - Python 2.7
 - GNU gcc/g++ 5.4
 - cmake 3.5.0+
 - python-wstool (`sudo apt-get install python-wstool`)
 - ROS Melodic and Gazebo 7
 - GNU Radio 3.7.3+
 - <a href="https://github.com/bastibl/gr-ieee802-11" target="_blank">gr-ieee802-11</a>
 - Swig 3.0
 - LZ4 1.7.0+

**Note that gr-ieee802-11 is included as a package in this project (i.e. no need to clone it separately).**
 

Follow <a href="http://wiki.ros.org/melodic/Installation/Ubuntu" target="_blank">these</a> instructions in ROS' official website to install ROS Melodic and Gazebo 7 on Ubuntu 18.04. We recommend installing _desktop-full install_ (`ros-melodic-desktop-full`).

These additional ROS packages are also required, but not all are supported as packages (yet?) in the Melodic install:
 - ros-melodic-robot-state-publisher
 - ros-melodic-robot-pose-publisher
 - ros-melodic-joint-state-publisher
 - ros-melodic-costmap-2d

These two packaes appear to not be natively supported as ros packages to be installed (e.g. via sudo apt-get install) within the ROS Melodic distribution.  We'll get to these later (below).
 - ros-*-turtlebot
 - ros-*-kobuki

Some subset of these additional ROS packages is required to teleoperate the robots and perform sensing:
 - ros-*-kobuki-controller-tutorial
 - ros-*-kobuki-core
 - ros-*-kobuki-description
 - ros-*-kobuki-desktop
 - ros-*-kobuki-gazebo
 - ros-*-kobuki-gazebo-plugins
 - ros-*-kobuki-keyop
 - ros-*-kobuki-node

The following command should install all the sudo-package available dependencies (for Melodic):

```
sudo apt-get install  ros-melodic-robot-state-publisher ros-melodic-robot-pose-publisher ros-melodic-joint-state-publisher ros-melodic-costmap-2d 

```

We will get to the installation of the remaining packages below (by bringing the appropriate package sources into the catkin workspace and compiling them there).


## Installing ERA

If not done yet, source the ROS environment setup file:

```
source /opt/ros/kinetic/setup.bash
```

### Fresh Install with No Preexisting Catkin Workspace

```
cd ~
mkdir -p catkin_ws/src
cd catkin_ws/src
catkin_init_workspace
git clone https://github.com/IBM/era.git
cd ..
wstool init src src/era/era.rosinstall
```

### Installation into an Existing Workspace

```
cd catkin_ws/src
git clone https://github.com/IBM/era.git
cd ..
wstool merge -t src src/era/era.rosinstall
```


### Installation of Remaining ROS Components
At this point we have our catkin workspace and we will need to populate the remaining required ROS components for Melodic.  To to this, make sure you are in your catkin worspace src directory, e.g.:
```
cd catkin_ws/src
git clone https://github.com/ros-perception/ar_track_alvar.git
git clone https://github.com/ros/common_msgs.git
git clone https://github.com/ros-perception/depthimage_to_laserscan.git
git clone -b release/0.62-melodic https://github.com/stonier/ecl_core.git
git clone https://github.com/yujinrobot/kobuki.git
git clone https://github.com/ros-perception/openslam_gmapping.git
git clone https://github.com/GT-RAIL/robot_pose_publisher.git
git clone https://github.com/turtlebot/turtlebot.git
git clone https://github.com/turtlebot/turtlebot_simulator.git
git clone https://github.com/yujinrobot/yocs_msgs.git
git clone https://github.com/yujinrobot/yujin_ocs.gie 
```
This should populate the catkin_ws/src with the required packages.

### Build all the catkin worspace components
Once all the packages are cloned into the catkin workspace src directory, you should be ready to build the ERA workload.  To check, a list of the src directoy should include the following packages:
```
% cd catkin_ws/src
% ls -1 
ar_track_alvar
CMakeLists.txt
common_msgs
depthimage_to_laserscan
dsrc
ecl_core
era
era_gazebo
kobuki
openslam_gmapping
robot_pose_publisher
slam_gmapping
turtlebot
turtlebot_simulator
yocs_msgs
yujin_ocs
```
Your directory may include additional packages, depending on whether this is a dedicated ERA workspace or a pre-existing one, etc.  At this point, you should be ready to start the build.  
```
cd catkin_ws
catkin_make
source devel/setup.bash
```
Note that this will take a little while.  If you wish to parallelize the make process, you can add the -j 
N option to catkin_make (replacing 'N' with the number of processors you wish to employ in the catkin_make
 processing).

### Installation of GNU Radio Components

ERA includes components implemented in GNU Radio (gr-ros_interface, gr-foo and gr-ieee802-11) that have to be built and installed separately as explained next. The <a href="https://github.com/bastibl/gr-ieee802-11" target="_blank">gr-ieee802-11 project</a> is the GNU Radio-based implementation of an IEEE 802.11p transceiver while the <a href="https://github.com/bastibl/gr-foo" target="_blank">gr-foo project</a> includes a collection of custom blocks that are used by gr-ieee802-11. The gr-ros_interface project implements the interface to connect together the ROS and GNU Radio "worlds".

Build and install gr-ros_interface:

```
cd ~/catkin_ws/src/dsrc/gr-ros_interface/
mkdir build
cd build
cmake ..
make
sudo make install
sudo ldconfig
```

Build and install gr-foo:

```
cd ~/catkin_ws/src/dsrc/gr-foo/
mkdir build
cd build
cmake ..
make
sudo make install
sudo ldconfig
```

Build and install gr-ieee802-11:

```
cd ~/catkin_ws/src/dsrc/gr-ieee802-11/
mkdir build
cd build
cmake ..
make
sudo make install
sudo ldconfig
```

Generate the GNU Radio Python flowgraph:

Finally, the GNU Radio-based implementation of the IEEE 802.11p transceiver has to be generated using the GNU Radio Companion compiler (`grcc`):

```
cd ~/catkin_ws/src/dsrc/gr-ieee802-11/examples
grcc ./wifi_transceiver.grc -d .
```


## Running ERA

Refer to the main README.md file at <a href="https://github.com/IBM/era_gazebo" target="_blank">The ERA Git Repository</a> for the rest of the use of ERA.

## Contributors

Augusto Vega (IBM)  
Akin Sisbot (IBM)  
J-D Wellman (IBM)

## Current Maintainers

ajvega@us.ibm.com  
easisbot@us.ibm.com  
wellman@us.ibm.com

## FAQs



## References

