# Demo simulating 2 vehicles with each running on a separate computer

The default launch file of ERA, era.launch, launches a single simulator with two robots and expects to run in a single machine. In this page we describe a demo that allows ERA to run in two computers each running its own simulator.

## Requirements

No additional requirements.

## Limitations

Currently the system runs only for 2 computers. More computers are not supported due to the lack of broadcast functionality in the udp_sink of GNURadio.

## Configuration

At each computer, please do the following:
* Open the file ``wifi_transreceiver.grc`` with ``gnuradio-companion``, and change the IP Addresses of UDP Source and UDP Sink blocks to indicate current and target computer IPs.
* Open the file ``era_gazebo/launch/v2v.launch`` and change the ``robot_name`` to the desired name of the robot for that computer. Also change the ``remote_port`` and ``local_port`` parameters in the same file.

## Running

The following two commands runs the demo:
* roslaunch era_gazebo era_single.launch
* roslaunch era_gazebo v2v.launch

A blue box should appear in Gazebo representing the other vehicle.



