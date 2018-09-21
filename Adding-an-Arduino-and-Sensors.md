## Adding and Arduino
Buy an [Arduino UNO](https://www.amazon.com/Arduino-Uno-R3-Microcontroller-A000066/dp/B008GRTSV6/ref=sr_1_6?ie=UTF8&qid=1527998729&sr=8-6&keywords=arduino) (any other arduino would work too), and connect it to R-PI via USB.

IN YOUR R-PI Copy '[sketchbook](https://github.com/CHARISMAlab/chairbot/tree/master/sketchbook/) folder' in your root directory.

IN YOUR R-PI Type this command to find the port to which arduino is connected to-
`ls /dev/tty*`

You should see /dev/ttyACM0 or something like that showing up after you connected the arduino, this way you know which port arduino is connected to. We will be using this port-name in the makefile that is present in the 'sketchbook' folder.

Now that you have an arduino connected to our R-PI, you can upload sketches to it via terminal. Go to the next section to see how to do that.

## Adding Touch Sensors
We are using Adafruit MPR121 12-Key Capacitive Touch Sensor Breakout board for our ChairBots.

1. Buy the [MPR121 touch sensor by Adafruit](https://www.adafruit.com/product/1982), and [follow these tutorials](https://learn.adafruit.com/adafruit-mpr121-12-key-capacitive-touch-sensor-breakout-tutorial/overview)! Now after following the tutorials you should be able to test the touch sensor working.

2. We are using [Copper tapes](https://www.amazon.com/Copper-Conductive-Adhesive-1inch-12yards/dp/B018RDZ3HG) as the conducting surface for our touch sensor, which will be connected to our board via connecting wires and hold together using heat shrinks, as seen in the images below -

3. Place the touch sensors wherever you'd like on the ChairBot. You may refer to our sensor locations as seen in the images below -

Note: the numbers 00, 01... 06 indicate the channel number on the MPR121 touch sensor (which has 12 channels in total).

![](https://github.com/CHARISMAlab/chairbot/raw/master/Images-for-WIKI/sensor01.png)
![](https://github.com/CHARISMAlab/chairbot/raw/master/Images-for-WIKI/sensor02.png)
![](https://github.com/CHARISMAlab/chairbot/raw/master/Images-for-WIKI/sensor03.png)



