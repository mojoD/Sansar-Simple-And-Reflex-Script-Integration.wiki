# Overview

The Movement Controller Script is written to be able to control the physical movements of an object in terms of position and rotation over time.  You identify a series of Movement Instructions which identifies the relative position to move the object to and the rotation of the object over a period of time based on receiving an event to start the Movement playing. Also, you can define a "Done Event" that will be sent when the Movement has completed.  

# Configuration

The Movement Controller Script uses comma delimited strings called Movement Instructions that define how the object is to move over time.  There are up to 18 Movement Instructions that can be set for the script.  The Movement Instruction has the following format:

* **Movement Event Name** - the defined movement will happen when it "hears" this event.
* **Movement Done Event** - when the movement finishes this event is sent.
* **X Position to Move To** - the X Position to Move to relative to the current position of the object.
* **Y Position to Move To** - the Y Position to Move to relative to the current position of the object.
* **Z Position to Move To** - the Z Position to Move to relative to the current position of the object.
* **X Rotation** - the number of degrees on the X axis to rotate the object.
* **Y Rotation** - the number of degrees on the Y axis to rotate the object.
* **Z Rotation** - the number of degrees on the Z axis to rotate the object.
* **Movement Duration** - the number of seconds in which to accomplish the movement.  This can be whole seconds and parts of a second (i.e. 1.45 seconds).

![](https://github.com/mojoD/Sansar-Simple-And-Reflex-Script-Integration/blob/master/images/Movement.png)