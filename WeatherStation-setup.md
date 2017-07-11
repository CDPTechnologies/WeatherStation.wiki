# Project Goals
The main goal of the project is to provide a simple application with GUI to output information from sensors with graphs and graph history.

## Structure
1. Inside - Application to read information from sense hat sensors.
2. Outside - Application to read information from sense hat sensors which are placed outside.
3. GUI - Provide a graphical representation of the data which is inputted from the sensors placed at different locations.

#### Device selection from the network
Firstly,  we need to select our raspberry pies and give them information which one is gonna run which application.  
For that press configure on the left sidebar.Should look like this  

![](http://i.imgur.com/m4O3VeE.png)  
![](http://i.imgur.com/B6SZAcd.png)
*Under Networks tab press select on Ethernet row and wait for the CDP Studio to scan your network.*  
![](http://i.imgur.com/GUr3Oa7.png) 
![](http://i.imgur.com/zWc0mNc.png)
Find Your raspberry pi devices from the device list and add the usernames and passwords so that CDPStudio can connect to them.
![](http://i.imgur.com/1RN2vU3.png) 
![](http://i.imgur.com/2wEnORr.png) 
If you have inserted correct information for your devices. It should show you the vendor name and MAC address.
Next step is to give each raspberry pi their application which is done in Application tab  
Move to application tab and select the devices for your applications.
GUI should be placed on the device that uses a display. Inside and Outside should be placed on devices that are outposts.  
If you have everything done it should look like this.
![](http://i.imgur.com/v6tBTmc.png)
![](http://i.imgur.com/SIOUCxt.png)
**Make sure you have the raspberry pi kit installed. If not then redownload the [CDPStudio Installer](http://cdpstudio.com/getstarted) and update your toolkits**

#### Adapter
CDPStudio uses i2c module do get information from the sensor. For that, to work you have to specify the adapter location.
Which was done at raspberry pi setup. The Default adapter location is `/dev/i2c-1`.
![](http://i.imgur.com/ivtqVfw.png)  
![](http://i.imgur.com/Uv9gmfg.png)
*Open up WeatherStationSystem and select inside and select sensor*
![](http://i.imgur.com/LkQ0lWE.png)
![](http://i.imgur.com/mHDS8qK.png)
*Click on the Properties tab to expand it and look for adapter field and add /dev/i2c-1 to its value*
![](http://i.imgur.com/D25ImoA.png)
![](http://i.imgur.com/vdGwFNg.png)
If all is correct should look like this.

### UI
![](http://i.imgur.com/iPb6hxD.png)

### Routing
![](http://i.imgur.com/R6mNlWo.png)
