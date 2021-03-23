ERA and CARLA use ROS to communicate each other. Standalone ERA currently does not have a way to read from or write to CARLA however it is not a complicated task to add that functionality.

### How the system works? 

CARLA is a driving simulator using unreal engine to simulate environments, vehicles, pedestrians, and sensors. It has a server-client architecture which means that you need to run Carla as a standalone application and interact with it through its API. CARLA's API is written in Python. 

CARLA also has a ROS interface to easily interact with the ROS world. It is called [ros-bridge](https://github.com/carla-simulator/ros-bridge). It basically uses CARLA's API and translate the sensor and position data to ROS topics. It also allows ROS nodes to control vehicles in CARLA using velocity commands.

ERA (master branch) uses ros-bridge to 

 