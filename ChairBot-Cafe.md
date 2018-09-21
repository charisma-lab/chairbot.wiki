#  Semi-Autonomous Version
## Running the Programs
**Central Server (Laptop)**
1. Run the commands:
   * `source ~/catkin_ws/devel/setup.bash`
   * `export ROS_IP=192.168.1.64` 				(local inet IP address)
   * `export ROS_MASTER_URI=http://192.168.1.64:11311` 	(local inet IP address)
   * `roslaunch central_server start_cafe.launch`

**ChairBots**  

2. Run the commands:
   * `source ~/catkin_ws/devel/setup.bash`
   * `export ROS_IP=192.168.1.73` 			(local inet IP address)
   * `export ROS_MASTER_URI=http://192.168.1.64:11311` 	(local inet IP address)

3. Run the following command dependent on which ChairBot should act as which social role
   * `roslaunch neato_node Host.launch`
   * `roslaunch neato_node Waiter.launch`
   * `roslaunch neato_node RoboChair.launch`
