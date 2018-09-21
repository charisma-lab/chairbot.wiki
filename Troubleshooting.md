General Instructions
These instructions are applicable to the all the guides listed above. Each of the following parts will need to be ran on their own terminal window/ or tab. The steps used to run a ChairBot are replicable for each ChairBot needed. All the steps are under the assumption the neato-botvac and raspberry pi are turned on, a PS4 controller is connected to the laptop via bluetooth, and both the laptop and the raspberry pi(s) are all connected to the same WiFi network. If not, please complete the steps mentioned above.

Laptop / Central Server
Open a terminal window
If the inet IP address of the computer is unknown
Run the command: sudo ifconfig
Locate the inet addr of wlan0
Run the commands:
source ~/catkin_ws/devel/setup.bash
export ROS_IP=192.168.1.64 				(local inet IP address)
export ROS_MASTER_URI=http://192.168.1.64:11311 	(local inet IP address)
Run the desired launch file
Ex: roslaunch central_server sub.launch

Current Programs
Each program will be referenced in the corresponding guide.

cafe.launch
Specifically for running the fully autonomous version of the ChairBot Cafe
Runs the localization program in the background
Start.launch
Original launch file
The arrows are: Up - ChairBot01, Right - ChairBot02, Down - ChairBot03, Left - All ChairBots
Start_all.launch
Accommodates 4 ChairBots by moving the All ChairBot button to be L1, and Left - ChairBot04
Start_cafe.launch
Accommodates 4 ChairBots, Left - ChairBot04, but there is no All ChairBot button
Can be modified to use the Share button
Start_flock.launch
Accommodates 4 ChairBots by moving the All ChairBot button to be Share, so that L1 can be used for other functions
Start_ui.launch
Starts the websocket to be used for Abrar’s user interface

ChairBot / Raspberry Pi
Open a new terminal window
Ssh onto a raspberry pi
One of the following commands - the latter if the first does not work right away
ssh chairbot01@chairbot01-desktop.local
Ssh chairbot01@192.168.1.73
ssh chairbot02@chairbot02-desktop.local
Ssh chairbot02@192.168.1.136
ssh chairbot03@chairbot03-desktop.local
Ssh chairbot03@192.168.1.205
ssh chairbot04@chairbot04-desktop.local
Ssh chairbot04@192.168.1.99
Enter the password of the raspberry pi
All current passwords are: raspberry
If the inet IP address of the raspberry pi is unknown
Run the command: sudo ifconfig
Locate the inet addr of wlan0
Run the commands:
source ~/catkin_ws/devel/setup.bash
export ROS_IP=192.168.1.73 			       (local inet IP address)
export ROS_MASTER_URI=http://192.168.1.64:11311    (IP address of computer)
Run the desired launch file
Ex: roslaunch neato_node sub.launch

Current Programs
Each program will be referenced in the corresponding guide.

cafe.launch
Specifically for running the fully autonomous version of the ChairBot Cafe
dance.launch
Specifically for a chair planning to run ChairDance Pt 1 (RFF)
dom.launch 
One of the original programs, does not have speed ramping capabilities
flock.launch
Specifically for the Kaleidoscope dance
Flock-small.launch
The program is the same as flock.launch except for Phase 2 (the variety of shapes are cut down to only their small version
Host.launch
This program is for the ChairBot that will play the social role of “Host” within the semi-autonomous version of the ChairBot cafe
Sub.launch
One of the original programs, does have speed ramping capabilities
Sub2.launch 
The program launches the arduino startup enabling touch sensors
sub-buttCont.launch
Beginner program to easily manipulate the geometric buttons (Triangle, Circle, Cross, Square)
roboChair.launch
This program is for the ChairBot that will play the social role of “Utility ChairBot” within the semi-autonomous version of the ChairBot cafe
Ui.launch
Specifically listening for twist messages from a user interface
Waiter.launch
This program is for the ChairBot that will play the social role of “Waiter” within the semi-autonomous version of the ChairBot cafe


Basic Controller Guide
This will be using the start_all.launch file as a reference for the PS4 Controller functions.


Additional Tips / Comments
*** Using SAMBA to navigate the file system between the laptop and the raspberry pi(s) is very useful.**
* Files can be copy and pasted directly into the directory using file explorer
* Note: If ROS cannot use/ see the file, 
* Navigate (cd) to the directory with the file in question
* If the file in question does not have a green text color
* `chmod +x` (specified file)
* If it does, please check the launch file
*** The joystick/ controller is not working**
* Check if connected to laptop
* If it connects and then turns off soon, charge battery
* Check launch file and see if the joystick is appearing in the specified directory 
*** /ACM1 is not found on raspberry pi launch**
*Make sure that chair is on
*Make sure that the the connecting wire is plugged into the robot and the raspberry pi
*Make sure that if an arduino is connected to the raspberry pi, that the arduino cord was plugged in first, then the robot cord
*Make sure that the cord connecting to the robot is able to transfer data
*** ROS_Master is not found on raspberry pi launch**
* Determine if the central server’s launch file is running
* That the export ROS_IP and export ROS_MASTER_URI was done correctly on the laptop and the raspberry pi’s terminals
*** The speed of the ChairBot keeps decreasing to 0 or increasing to 330**
* Decrease the speed to 0 and hold for 0.5 secs, Increase to 330 and hold for 0.5 secs
* The program will then disable automatic ramping
*** Programs are unresponsive**
* Ctrl + C , and restart programs
