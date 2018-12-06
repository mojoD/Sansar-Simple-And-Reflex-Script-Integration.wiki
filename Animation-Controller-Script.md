# Overview

The Animation Controller Script is used to be able to play portions of an animation based on simple script events.  This script was originally intended to be used in the following scenario.  An animator has several animations, such as, idle,  sit, play guitar, stand up, etc.  They combine them into a single animation in their 3d creation tool (blender, 3ds Max, Maya, etc).  The export them as an FBX and import them into Sansar.  Now you want to be able to play these animations based on commands you send it.  These commands could be sent via chat, PC keyboard or any other Simple Script Trigger.  This script enables you to do this.  Also, this script allows you to string together a series of animations playing one then another and then another (i.e. when one portion of the animation finishes it can call another portion of the animation).  

# Configuration

The Animation Controller Script uses Animation Clips to animate.  These animation clips are strings that you configure that tells the Script part of the animation to play and when to play it.  The Animation clip has the following format:
* Animation Event Name - the clip will run when it "hears" this event
* Animation Done Event - when the clip finishes this event is sent
* Start Frame - the frame to start the animation playing from
* Last Frame - the frame to play the animation to
* Playback Type - how to play this animation clip.  The choices are:
** PlayOnce - Plays the clip just one time
** LoopX - Where X is a number like Loop5 or Loop 10.  Plays the animation X times.  Loop5 will play the animation 5 times.
** Loop - if there is no number after the Playback Type then it will loop the animation until it gets another Animation Event.
* Playback Speed - 1 is normal speed.  2 is twice as fast. .5 is half as fast.
* Blend Duration - not yet implemented.

![](https://github.com/mojoD/Sansar-Simple-And-Reflex-Script-Integration/blob/master/images/npcanimationsNew.png)

The above is an example of a animated character that is playing guitar.  