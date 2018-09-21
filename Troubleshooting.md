# Using SAMBA to navigate the file system between the laptop and the raspberry pi(s) is very useful.
* **Files can be copy and pasted directly into the directory using file explorer**
* **Note: If ROS cannot use/ see the file,** 
* _Navigate (cd) to the directory with the file in question_
* _If the file in question does not have a green text color_
* `chmod +x` (specified file)
* _If it does, please check the launch file_
# The joystick/ controller is not working
* Check if connected to laptop
* If it connects and then turns off soon, charge battery
* Check launch file and see if the joystick is appearing in the specified directory 
# /ACM1 is not found on raspberry pi launch
*Make sure that chair is on
*Make sure that the the connecting wire is plugged into the robot and the raspberry pi
*Make sure that if an arduino is connected to the raspberry pi, that the arduino cord was plugged in first, then the robot cord
*Make sure that the cord connecting to the robot is able to transfer data
# ROS_Master is not found on raspberry pi launch
* Determine if the central server’s launch file is running
* That the export ROS_IP and export ROS_MASTER_URI was done correctly on the laptop and the raspberry pi’s terminals
# The speed of the ChairBot keeps decreasing to 0 or increasing to 330
* **Decrease the speed to 0 and hold for 0.5 secs, Increase to 330 and hold for 0.5 secs**
* _The program will then disable automatic ramping_
# Programs are unresponsive
* **Ctrl + C , and restart programs**
