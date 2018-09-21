If you have followed [these instructions](https://github.com/CHARISMAlab/chairbot/wiki/Controlling-ChairBot-with-a-PS4-Controller) and can control 1 ChairBot with the PS4 controller. Boot up other ChairBots just like you booted up the first ChairBot and follow the same commands on the multiple ChairBots. The current launchfile lets you switch between different ChairBots by pressing the different directional button on the PS4 controller. So, you can control 4 ChairBots with just one PS4 controller.

NOTE: The R-PI code given in this repo has '03' written at many places (all over the place)... that is because this repo contains files for ChairBot03 only. When you will be copying this codebase for other ChairBots, you will have to rename these instances to 01, or 02, or 04... etc.

Then, just like last time, follow these steps for running -

1. IN YOUR PC, in the terminal run this commands:

`roslaunch central_server start.launch` //PC runs the master, so this command needs to be executed first

2. IN ALL YOUR R-PIs, in the terminal run these commands:

`roslaunch neato_robot dom.launch` OR `roslaunch neato_robot sub.launch` OR others...

NOTE: If you will check [this folder](https://github.com/CHARISMAlab/chairbot/tree/master/neato_robot/neato_node/launch) in your R-PI, you can find many different launch files, each running different combinations of python-nodes which can be seen by opening a launch file. Node files can be found [here](https://github.com/CHARISMAlab/chairbot/tree/master/neato_robot/neato_node/nodes).

![](https://github.com/CHARISMAlab/chairbot/blob/master/Images-for-WIKI/basic_controller.png)