## Running the Programs
**Central Server (Laptop)**
1. Run the commands:
   * `source ~/catkin_ws/devel/setup.bash`
   * `export ROS_IP=192.168.1.64` 			(local inet IP address)
   * `export ROS_MASTER_URI=http://192.168.1.64:11311` 	(local inet IP address)
   * `roslaunch central_server dance.launch`

**ChairBots**

2. Run the commands:
   * `source ~/catkin_ws/devel/setup.bash`
   * `export ROS_IP=192.168.1.73` 			(local inet IP address)
   * `export ROS_MASTER_URI=http://192.168.1.64:11311` 	(local inet IP address)
   * `roslaunch neato_node dance.launch`

## Controlling ChairBots
![](https://github.com/CHARISMAlab/chairbot/blob/master/Images-for-WIKI/chairbot_dance_controller.png)
