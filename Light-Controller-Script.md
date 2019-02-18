## Overview

The Light Controller is script to control various effects on a light.  You can program up to 18 light effects that can be called using Simple Script Events.  Each light effect is set using a control string.  You can use this to be able to change the properties of a light by sending simple script events using chat commands or any other trigger controller.  At the end of this wiki, you will see how it can be used to create disco lights that a DJ could control via chat commands.

## Configuration

The light controller script is placed on a 3d model/object like a can light.  The script is used to control the lighting properties.  Other scripts like the Animation Controller Script can be used to control moving the light like in the Disco Light example below.

![](https://github.com/mojoD/Sansar-Simple-And-Reflex-Script-Integration/blob/master/images/light1.png)

The Light Controller can control up to two lights in the object.  In the disco example below, a spot light and a point light was used.  The spot light was the main light coming out of the can light and the point light was used to create the effect of the bulb lighting the interior or the can.  

![](https://github.com/mojoD/Sansar-Simple-And-Reflex-Script-Integration/blob/master/images/light2.png)

The Light Controller Script uses control strings that act as small programs for the light controller.  These strings provide new properties for the light.  Only one control string at a time can be active.  You change the control string to use by sending simple events using chat commands or other triggers.  

![](https://github.com/mojoD/Sansar-Simple-And-Reflex-Script-Integration/blob/master/images/light5.png)

The Light Controller Script Control Strings have the following parameters that can be set:

* **Event Name** - 


## Making it a Disco Light