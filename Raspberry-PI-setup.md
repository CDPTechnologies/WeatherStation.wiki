# Important Information
For you to make your own weather station you need the following items:
* Raspberry Pi model B x 3
* Sense hat shields x 2
* micro SD card x 3
* micro SD card adapter x 1
# Assembly
### Weather outposts
Unpack your two Raspberry Pi-es for your weather outposts and two sense hat shields.

For this step, you need a cross head screwdriver.

Install your sense hat shields to you two Raspberry Pi-es.

- Screw in the standoffs onto your sense hat.
![](http://i.imgur.com/Nd8dIOy.jpg)
- Connect the sense hat to your Raspberry Pi and screw in the last screws.
![](http://i.imgur.com/ZtDJQSs.jpg)
***
### Control post
For this step, you should unpack your touchscreen display and your last raspberry pi and a screwdriver.

You should have some assembly already done from the factory. There should be a board on the back of the display with a small ribbon cable connected from display to the connector on the top of the board.
If that is not the case you should connect the small ribbon cable to the small connector on top of the board.

Take out your four wires and your one ribbon cable.

- Screw in the standoffs onto your touchscreen shield
![](http://i.imgur.com/l5AJ3Le.jpg)
- Connect the ribbon cable. From the seven-inch display to your Raspberry Pi.
![](http://i.imgur.com/jiLJYnm.jpg)
- Look at the following pin layout and connect the wires to their location. __The color of the wires does not matter.__

![](https://pinout.xyz/resources/raspberry-pi-pinout.png)

>[image of raspberry pi gpio]

For this example, black was used for GND and red for 5V output. 
Yellow for SCL and Green for SDA.
* GND: pin 6
* 5V: pin 2
* SCL: pin 5
* SDA: pin 3
# Configuration
## Operating system

For this tutorial, we are gonna use "raspbian Jessie lite" which is downloadable from Rasberry Pi official website. 
___It is suggested for beginners to download the beginner version from the Raspberry Pi official website and follow the guide from there.___

If you have finished downloading your "raspbian Jessie lite"
The next thing you need is an SD card flashing tool
In this tutorial, we are gonna use *Etcher version 1.0.0* which is suggested by raspberry pi.
![](http://i.imgur.com/v9fozh0.png)

***Repeat this step for all your SD cards***
***
### Network Configuration
**Insert one of your SD cards to the slot on Raspberry Pi**

Raspberry Pi model b has built in wifi support but you have to configure it first.

**Plug in your ethernet cable and power cable to your raspberry pi.**

Wait for the light array on your sense hat module to stop working.

Next step is to locate at which network address your Rasberry Pi is at.  
You can do this either looking up the IP from the router or scan the network.
We are gonna use the latter method.  
There are multiple tools available for scanning your network.

For this tutorial, we are gonna use ***IPScanner*** which is easy and portable.

#### IPScanner
![](http://i.imgur.com/WDYxvuH.png)  
*Press run*  

![](http://i.imgur.com/1uiLP4o.png)
*Press Scan*  
***For easier detection it is suggested to connect only one Rasberry Pi to the internet at this time.***  
If raspberry pi is correctly connected to the internet. The list should contain it this way.  
![](http://i.imgur.com/mqos9CU.png)  
Now that you have your IP. We're gonna access it with Putty which is an SSH client.
#### Putty
![](http://i.imgur.com/q7rYIkJ.png)  
Insert IP to the correct field. Make sure you select “Connection Type SSH”.
Then press open.  
![](http://i.imgur.com/P4i4xKF.png)  
If the connection was established a login prompt should pop up.  
Default login credentials
>username:pi  
>password:raspberry  

*** Make sure to write down all the IPs of all the raspberry pies they are needed in further steps ***
#### Wifi
Make sure you have your wifi details written down.  
We are gonna use nano editor for this part if you're experienced with any other editor feel free to use it.  
Write `sudo nano /etc/wpa_supplicant/wpa_supplicant.conf`

![](http://i.imgur.com/0epMNEC.png)  

You should see something like this.  
Now edit the following lines in the next code block with your wifi psk and ssid.  
***SSID is wifi name***  
***psk is wifi password***  
`network={ssid="name"psk="password"}`  
Now append it after update_config=1.  
To save file press CTRL+X.

#### Static IP
***Open up your cmd and write ipconfig and look for a Default Gateway line and write the value of that down.***  

Write `sudo nano /etc/dhcpcd.conf` to your command line.Press CTRL+W and CTRL+V to get to the bottom of the file.  
Edit the lines within code block with your information.  
`interface wlan0  
static ip_address=Raspberrypi ip  
static routers=gateway  
static domain_name_servers=gateway`

If your home router uses default settings you should not run into any problems.  
Append those lines after `nohook lookup-hostname` and save the file.

#### Turning off power saver for wifi
To make sure your wifi doesn't disconnect. We need to turn off power save for wifi.  
Type `sudo nano /etc/rc.local` and add `sudo iw dev wlan0 set power_save off` before `exit 0` and save the file
#### Configuring your dependencies
write `sudo nano /etc/apt/sources.list`  
![](http://i.imgur.com/ombg4vi.png)  
Remove the # in front of deb-src and save the file

To make sure your Raspberry Pi is on the latest updates it's recommended to write `sudo apt-get update` and `sudo apt-get upgrade` to the command line and wait for them to finish.  
If a prompt comes up press y and enter.


#### Modules
It is required to enable I2C module so software can read the input from sensors.  
Write `sudo raspi-config`. Select interfacing options. Choose I2C press enter and enter. Move to finish with the tab key.  

#### I2C

The next step is to install tools for your i2c module. 
Write `sudo apt-get install i2c-tools` wait for it to finish.  
If a prompt comes up press y and enter.
Write `i2cdetect -l` you should see something like this.   
`i2c-1   i2c             bcm2835 I2C adapter                     I2C adapter`
If the first field isn't `i2c-1` write that down you'll need that later.  
If something went wrong repeat the steps before.

Congratulations you should be finished with configuring your weather outposts.
Now write `sudo reboot` and ***Repeat these steps for your other outposts***.

### Desktop Environment
***This step is only for the raspberry pi with the display***  
We need to install desktop environment for your control post for it to display the GUI.  
Write `sudo apt-get install lxde-core lxappearance` and wait for it to finish.
Then write `sudo apt-get install lightdm` and wait for it to finish.  

If that's all done you should be done with your Raspberry Pi configuration.



