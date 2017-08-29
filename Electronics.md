# Important Information
For you to make your own weather station you need the following items:
* Raspberry Pi model B x 3
* Sense HAT shields x 2
* micro SD card x 3
* micro SD card adapter x 1
# Assembly 
### Weather outposts
Unpack your two Raspberry Pi-es for your weather outposts and two sense HAT shields.

For this step, you need a cross head screwdriver.

Install your sense HAT shields to you two Raspberry Pi-s.

- Screw in the standoffs onto your sense HAT.
![](http://i.imgur.com/Nd8dIOy.jpg)
- Connect the sense HAT to your Raspberry Pi and screw in the last screws.
![](http://i.imgur.com/ZtDJQSs.jpg)
***
### Control post
For this step, you should unpack your touchscreen display and your last Raspberry Pi and a screwdriver.

You should have some assembly already done from the factory. There should be a board on the back of the display with a small ribbon cable connected from display to the connector on the top of the board.
If that is not the case you should connect the small ribbon cable to the small connector on top of the board.

Take out your four wires and your one ribbon cable.

- Screw in the standoffs onto your touchscreen shield
![](http://i.imgur.com/l5AJ3Le.jpg)
- Connect the ribbon cable. From the seven-inch display to your Raspberry Pi.
![](http://i.imgur.com/izv04yt.jpg)
- Look at the following pin layout and connect the wires to their location. __The color of the wires does not matter.__

![](https://pinout.xyz/resources/raspberry-pi-pinout.png)

For this example, black was used for GND and red for 5V output. 
Yellow for SCL and Green for SDA.
* GND: pin 6
* 5V: pin 2
* SCL: pin 5
* SDA: pin 3



