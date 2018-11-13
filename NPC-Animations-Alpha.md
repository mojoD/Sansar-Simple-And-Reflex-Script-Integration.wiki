## How it Works

This is an animation controller.  This is the Alpha version.  Please get back to me if you have any suggestions.  You drop this script in an animated mesh.  It works by defining a series of clips.  A clip is a subset of the animation.  Each clip is defined by using a comma delimited string.  The fields in the string are:
* Trigger Event
* Start Frame
* End Frame
* Animation Play Time (PlayOnce, PingPong, Loop)
* Animation Speed (1 is normal, .5 would be half speed, 2 would be double speed)
* Blend

Example:

**Anim1,0,100,PlayOnce,1,0**

This would play frames 0 to 100 of the animation one time at normal speed.  Every time an animation clip is played the script sends out another event to let other scripts know that it has played the animation.  This event is named using the Animation Trigger Event Name and adding the suffix "Done" to it.  So in this example, after the clip is played it sends out the event named Anim1Done.  This allows you to coordinate and orchestrate animation clips.  For example, I use an animation that sticks out a tongue and it is 100 frames long.  I use the NPC Animation Script with these two Animation Clips Configured:

**Anim1,0,100,PlayOnce,1,0**

**Anim1Done,100,0,PlayOnce,1,0**

I had a simple collision script in a trigger volume that sends the Anim1 event.  The NPC consumes the Anim1 event and plays the frames 0 to 100, it then sends a Anim1Done event, it then consumes the Anim1Done event because of the second clip configuration, it then plays the animation backwards from 100 to 0.  So, basically when the avatar hits the trigger volume the tongue is stuck out and then goes back in.  Because it sends a simple event with the "Done" suffix after every Clip is played it can trigger not only clips in the NPC Animations, but, also other actions.  In the example, I had a simple teleport listening for the Anim1Done Event and then teleporting the avatar back 10 meters.  So, basically an avatar walks up to the trigger volume, a tongue comes out and touches the person, the person jumps back 10 feet as the tongue goes back to it's staring position.

Also, this script has an enable and disable trigger event you can configure like most other simple scripts.  By default, if the enable event is not defied (it is blank) it assumes that you want to start the script and not wait for an enable event (i.e. starts enabled).  There are 18 slots you can put clips in.  There should be no reason that you could have ans many NPC animation scripts in an animated object as you need.

[Animation of the NPC and the "tongue"](https://gyazo.com/0cdfd41abcd68243aba1d78999dc310c)
