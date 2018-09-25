# Action Instrument

The Action Instrument Script is a playable musical instrument.  You define what number keys that you want to have active and the Action Instrument listens for these active events.

![](https://github.com/mojoD/Sansar-Simple-And-Reflex-Script-Integration/blob/master/images/ActionInstrument.png)

**start Note** - the note on a keyboard that be the 1st note to calculate other notes from.  In this case, it is c2 which is the C 2nd octave on a piano.  

**scale In** - you can bring in different scales.  For example, in this example the chromatic scale is chosen which means every note on a piano.  That means that if you send in a message to play the 3rd note on the instrument it would play the d2 note (i.e. c2 is 1, c#2 is 2, d2 is 3).  If you chose the major scale then a message asking to play the 3rd note would play an e2 note (i.e. c2 is 1, d2 is 2, e2 is 3 using the major scale).  There are dozens of scales of available for the action keyboard and you can look at the documentation [here](https://github.com/mojoD/Sansar-Custom-Scripts/wiki/Scales-and-Chords).

**octaves In** - how many octaves the Action Instrument has active.  In this case it is 3.  So you can play any notes from c2 to b4.  

**loudness In** - controls the volume of the instrument.

**Stand Alone Instrument** - This identifies the instrument to play.  It must be accompanied by a SamplePack Script in the same object.  This uses the piano instrument that is contained in the SamplePack Script PianoSamplePack1V2 that is documented [here](https://github.com/mojoD/Sansar-Custom-Scripts/wiki/Scales-and-Chords).

**Base Event Name** - This is the Prefix for all messages being received by the Action Instrument.  In this example, the Base Event Name is set to KeySend.

**Number of Notes** - This is used in conjunction with the Base Event Name.  In this example, it is set to 48.  That means that the Action Instrument is listening for the messages KeySend1 thru KeySend48.  

This Script is meant to be paired with some type of trigger that will actually send the "KeySend1" type messages.  It is often paired with things like the Key Pressed Script that maps 40 keys on the PC keyboard to send messages like "KeySend1", but, can be paired with any Trigger/Sensor Script.

## PianoSamplePack1V2 Script



