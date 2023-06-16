# What is it?
The MSFSTouchPortalPlugin-PanelGrabber is a Plugin for Touc Portal to grab Screen Content and show it on Touch Portal. It is designed for Microsoft Flight Simulator 2020 but usable for other content showing on Screen.

# How it works?
For using with MSFS 2020 you have to create and additional virtual (invisable) or real screen for displaying the popped out panel you want to see in Touch Portal. The Panel grabber will grab the content of a specific location and show it in Touch Portal in a Button.

![](https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/Schematic.png?raw=true)

# Virtual Screen
If you pop out a MSFS 2020 panel (for example the G1000 panel), it will be displayed in the main view. The grabber is able to show this content also on Touch Portal but it's not really fine to see the Panel always on you main screen. You have to move it anywhere the grabber is able to grab the screen but it's not direct visible, a virtual screen.
There are two ways (known my me) how to create a virtual screen. 

1) HDMI Dummy
You can use a HDMI Dummy Plug which emulates a screen on your Graphic card. This is the way i do it and it works without any issues.

2) By Software
You can create an virtual screen by Software, not tested by me. see [here](https://youtu.be/ybHKFZjSkVY)

# Installation
Go to the Plugin Folder and download the latest Plugin [here](https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/tree/main/plugin)

Start TouchPortal and select the Gear-Symbol in the upper rigt corner.

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/Install01.png" width=20% height=20%>

Select "Import plug-in" in the menu.

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/Install02.png" width=20% height=20%>

Select the downloaded plugin file in the file browser.

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/Install03.png" width=20% height=20%>

Select "Trust Always" in the shown security message.

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/Install04.png" width=20% height=20%>

Select "ok" to end the import process.

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/Install05.png" width=20% height=20%>

The plugin is now installed.

# Actions, Events and States
The pligun offers some actions, events and states described below.

## Action - Move Window
This is a helper action to move the invisable screen an back. It used the following parameters:

* Window Name: The name of the Window, mostly shown in the header of the panel (switch MSFS to windowed mode to see it)
* Position X: Top left destination position of the window
* Position Y: Top destination position of the window
* width: destination with of the window
* height: destination heigt of the window

## Action - Init PanelGrabber
Initialisation of the panel grabber. This is needed for performance reasons. It used the following parameters:

* Pos X: Top left position of the rectangle where the grabber will start to capture the screen
* Pos Y: Top positionof the rectangle where the grabber will start to capture the screen
* Width: Width of the rectangle where the grabber will capture the screen
* Height: Height of the rectangle where the grabber will capture the screen
* Grid X: Cell size on Page grid of you Button in x direction
* Grid Y: Cell size on Page grid of you Button in z direction
* Tile Size: Cell size 8,16,32,64 or 128 pixel

So this has to be described more:
In Touch Portal a Button Icon has a pixel limit of 128x128 pixel but we want to capture more than that. If we use one Icon to display the captured image has to be resized to 128x128 pixel, but this is a little bit small. If we raise the grid size of our button to 2x2 than we can also raise the image size to 128*2 x 128*2.
In my Testpage ([here](https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/tree/main/pages/Test)) i am using a gridsize of 9x8 so the Image size can be 1152x1024 to capture. The action has to know the size of your button to calculate the correct image size, otherwise nowthing will be displayed!
With "Tile Size" you are able to reduce the image size quality to speed up the capture (maximum 128 pixel). It bust the a sqare of 2 (8,16,32,64 or 128).

* Compression Level: Image compression level 1--100

## Action - Grab Frame
This action will tell the plugin to capture one image, if finished, a "New Frame Available" Event will occur.

## Action - Release Memory
This action is used at the end when the Plugin is not used anymore to release the used memory.

## Event - New Frame Available
This event will occur when a new captured frame is available.

## State - Cell [x,y]
The value of this state holds the captured frame. You can use the "Change visuals by plug-in state" action (change the icon) with the "MSFS - PanelGrabber - Cell [x,y]=[0,0]" Value to show the image.

# Tutorials

## Testpage
<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage01.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage02.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage03.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage04.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage05.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage06.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage07.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage08.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage09.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage10.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage11.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage12.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage13.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage14.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage15.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage16.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage17.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage18.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage19.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage20.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage21.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage22.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage23.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage24.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage25.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage26.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage27.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage28.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage29.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage30.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage31.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage32.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage33.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage34.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage35.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage36.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage37.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage38.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage39.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage40.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage41.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage42.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage43.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage44.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage45.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage46.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage47.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage48.png" width=50% height=50%>

***

<img src="https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/blob/main/wiki/images/TestPage49.png" width=50% height=50%>

***



## Garmin G1000

Create the "MSFS Panel Graber State" value and the "MSFS_Panel_Grabber_Event" like described in the "Test" Tutorial above.

Download all pages [here](https://github.com/gagagu/MSFSTouchPortalPlugin-PanelGrabber/tree/main/pages/G1000) and import it. Sometimes Touch Portal adds a number after the name like "G1000_ALT" to "G1000_ALT0". Rename the pages and remove the numbers. 
