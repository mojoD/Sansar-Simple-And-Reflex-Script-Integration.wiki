# Action Synth Module

This module is the heart of my Synth Instrument that plays notes using an in world keyboard with your mouse or VR controllers, as well as, the PC Keyboard for input.  This documentation is not meant to show you how to wire up this module with your own instruments, but, only a gentle guide to the code that you can look at for ideas on how musical instruments work in Sansar.

![](https://github.com/mojoD/Sansar-Simple-And-Reflex-Script-Integration/blob/master/images/ActionInstrument.png)

**start Note** - the note on a keyboard that be the 1st note to calculate other notes from.  In this case, it is c2 which is the C 2nd octave on a piano.  

**scale In** - you can bring in different scales.  For example, in this example the chromatic scale is chosen which means every note on a piano.  That means that if you send in a message to play the 3rd note on the instrument it would play the d2 note (i.e. c2 is 1, c#2 is 2, d2 is 3).  If you chose the major scale then a message asking to play the 3rd note would play an e2 note (i.e. c2 is 1, d2 is 2, e2 is 3 using the major scale).  There are dozens of scales of available for the action keyboard and you can look at the documentation [here](https://github.com/mojoD/Sansar-Custom-Scripts/wiki/Scales-and-Chords).