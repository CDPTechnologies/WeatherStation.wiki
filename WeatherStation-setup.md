# Project Goals
The main goal of the project is to provide a simple application with GUI to output information from sensors with graphs and graph history.

## Structure
1. Inside - Application to read information from sense HAT sensors.
2. Outside - Application to read information from sense HAT sensors which are placed outside.
3. GUI - Provide a graphical representation of the data which is inputted from the sensors placed at different locations.

#### Device selection from the network
Firstly,  we need to select our Raspberry Pi-s and give them information which one is gonna run which application.  
For that press configure on the left sidebar. Should look like this  

![](http://i.imgur.com/F5gBdXZ.png)
*Under Networks tab press select on Ethernet row and wait for the CDP Studio to scan your network.*  
![](http://i.imgur.com/SkVidPf.png)
Find Your Raspberry Pi devices from the device list and add the usernames and passwords so that CDPStudio can connect to them.
![](http://i.imgur.com/X1Ncq41.png)
If you have inserted correct information for your devices. It should show you the vendor name and MAC address.
Next step is to give each Raspberry Pi their application which is done in Application tab  
Move to application tab and select the devices for your applications.
GUI should be placed on the device that uses a display. Inside and Outside should be placed on devices that are outposts.  
If you have everything done it should look like this.
![](http://i.imgur.com/yszmnHs.png)
##### kit
**Make sure you have the Raspberry Pi kit installed. If not then select from the help menu, the package manager then "add or remove components" and expand the CDP X.X.X list. Select Raspberry Pi 32bit kit and click next**

#### Adapter
CDPStudio uses i2c module to get information from the sensor. For that, to work you have to specify the adapter location.
Which was done at Raspberry Pi setup. The Default adapter location is `/dev/i2c-1`.
![](http://i.imgur.com/dtKdIFt.png)
*Open up WeatherStationSystem and select inside and select sensor*
![](http://i.imgur.com/QyYp2bu.png)
*Click on the Properties tab to expand it and look for adapter field and add /dev/i2c-1 to its value*
![](http://i.imgur.com/ukop7bl.png)
If all is correct should look like this.

### UI
![](http://i.imgur.com/CnUZQ9D.png)
To change the default meter you need to change to following values.
* minValue - Minimal value on the meter
* maxValue - Maximum value on the meter
* textPrefix - Prefix on the meter
* textSuffix - Suffix on the meter 

For more information about [GUI](https://www.youtube.com/watch?v=aSqWojuo-RU)

### Routing
![](http://i.imgur.com/U9PnQT2.png)
* You can use cdpRouting to link your graphical elements with your signals.
___
# Running
To Start, the project right click "weatherstationsystem" and press run.
___
# License

This project will run for 1 hour in trial mode. For more licensing info [click here.](http://cdpstudio.com/home-edition/#rpi-practical)
