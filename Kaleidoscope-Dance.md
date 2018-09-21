## Running the Programs
**Central Server (Laptop)**
1. Run the commands:
   * `source ~/catkin_ws/devel/setup.bash`
   * `export ROS_IP=192.168.1.64` 			(local inet IP address)
   * `export ROS_MASTER_URI=http://192.168.1.64:11311` 	(local inet IP address)
   * `roslaunch central_server start_flock.launch`

**ChairBots

2. Run the commands:
   * `source ~/catkin_ws/devel/setup.bash`
   * `export ROS_IP=192.168.1.73` 			(local inet IP address)
   * `export ROS_MASTER_URI=http://192.168.1.64:11311` 	(local inet IP address)
3.Choose one of the following programs
   * `roslaunch neato_node flock.launch`
    * Program as originally requested
   * `roslaunch neato_node flock-small.launch`
    * Only difference - Phase 2 only performs the small size of each shape

## Controlling ChairBots
The size of the shape performed by the pre-programmed shapes is dependent on the number the counter is at. (1 - Small , 2 - Medium , 3 - Large, 4 - Anything)

![](https://github.com/CHARISMAlab/chairbot/blob/master/Images-for-WIKI/kaleidoscope%20_dance.png)