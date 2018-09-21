Follow these instructions after you have turned the ChairBot ON, and make sure to connect the neato to R-PI via USB, and PS4 controller to the PC via USB/Bluetooth. Not doing this will show runtime port-errors in the following steps.

1. IN YOUR PC, in the terminal run this commands:

`roslaunch central_server start.launch //PC runs the master, so this command needs to be executed first`

2. IN YOUR R-PI, in the terminal run these commands:

`roslaunch neato_robot dom.launch` OR `roslaunch neato_robot sub.launch` OR others...

NOTE: If you will check [this folder](https://github.com/CHARISMAlab/chairbot/tree/master/neato_robot/neato_node/launch) in your R-PI, you can find many different launch files, each running different combinations of python-nodes which can be seen by opening a launch file. Node files can be found [here](https://github.com/CHARISMAlab/chairbot/tree/master/neato_robot/neato_node/nodes).