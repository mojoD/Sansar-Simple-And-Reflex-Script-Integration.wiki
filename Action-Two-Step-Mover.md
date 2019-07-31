# Action Synth Module

This module is the heart of my Synth Instrument that plays notes using an in world keyboard with your mouse or VR controllers, as well as, the PC Keyboard for input.  This documentation is not meant to show you how to wire up this module with your own instruments, but, only a gentle guide to the code that you can look at for ideas on how musical instruments work in Sansar.

![](https://github.com/mojoD/Sansar-Simple-And-Reflex-Script-Integration/blob/master/images/ActionSynthModule.png)

**Input Channel** - this is the channel the synthesizer is listening to.  This is paired with the keyboard keys that also have a setting for input channel.  This allows you to have more than one synth in an experience with each using a different input channel.  It is set to **K1** in this example.
