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

* **Event Name** - the light control string will be executed when it "hears" this simple event.
* **Light Intensity** - the intensity of the light.  From 0 to 100.
* **Light Color** - the color is set using the next four parameters.  
  * Light Mode1 below is an example of how to set a specific color for the light.  The fields are 1, 0, 0, 1.  It is using a structure called Sansar.Color that means the first value is the red value, the second value is the green value, the third value is the blue value and the fourth value is the alpha value.  These values must be between 0 and 1.  Since the Red Value is 1 and the Green and Blue values are 0 this means the light will be red.  Any color can be achieved using this Red/Green/Blue (RGB) value setting approach.  The Alpha value opacity of the color with 0 being transparent and 1 being opaque.  
  * Light Mode5 below is an example of using the random feature for setting the light color.  You call this functionality by putting the word random in the first (red) parameter.  It then ignores the next 3 light color parameters.  Using the word random means that light will be set to a random color at run time instead of you setting it to a specific color.
* **Light Angle** - is used for spot lights.  This is the cone angle of the spot light.  10 would be a tight spot light and 90 would be a wider spot light.  Valid values are 0.1 to 160.
* **Light Angular Falloff** - sets the edge of the spot light.  Valid values are 0 to 1.  A low value makes the edge of the light cone very sharp and defined.  A higher value will make the end of the light code fuzzier/softer and less defined.



## Making it a Disco Light