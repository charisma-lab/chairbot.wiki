## ChairBot Local Control

Now that the sensors are placed, you will now upload the test code '[touch.ino](https://github.com/CHARISMAlab/chairbot/blob/master/sketchbook/touch/touch.ino)' which currently uses 7 touch sensors and is incorporated into ChairBot's motion. This arduino code also supports an LED (which functions as a feedback to which ChairBot is connected). Follow the following steps to upload this code via terminal itself -

1. IN YOUR R-PI, go to the /sketchbook/touch folder, wherever you have that stored in your local directory.

2. You should see 2 files present in that folder, namely (1)_ touch.ino_, and (2) makefile. In the terminal window, type -
make upload

3. You should see a successful upload at the end, if there are errors, you may have to check the port and board details mentioned in the makefile.

4. Now, the arduino is all setup and the connections with the sensors are secure. You can go ahead and ros-launch files as you did by following [these steps](https://github.com/CHARISMAlab/chairbot/wiki/Controlling-Multiple-ChairBots-with-PS4-Controller) earlier. BUT, this time use/launch [sub2.launch](https://github.com/CHARISMAlab/chairbot/blob/master/neato_robot/neato_node/launch/sub2.launch) file in your R-PI.

5. If there are port errors, those can be fixed with setting correct port-names in the sub2.launch file.