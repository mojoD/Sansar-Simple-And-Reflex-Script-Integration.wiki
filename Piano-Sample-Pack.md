# Piano Sample Pack1 V2

The Sample Pack is used to map message numbers to samples and pitch offsets and make up an instrument in Sansar.  

![](https://github.com/mojoD/Sansar-Simple-And-Reflex-Script-Integration/blob/master/images/PianoSamplePack1V2.png)

**Sample1Name** - name of the Sample.  This must match the name of the sample used.

**Sample1** - name of the Sound Resource in Sansar containing the Sample.

You can load up to 10 Samples currently.

These Samples are mapped to actual incoming messages internally in the code.  The first entry is the name of the instrument (i.e. "piano"), the rest of the entries are pairs.  The first is the sample name to use, the second is the offset.  For example the first pair tells the Action Instrument playing the samples to use "BrightPianoC2" sample and pitch offset it -25 (i.e. 25 semitones lower than C2).  You can page through the code here to see how it maps samples and offsets to make up all the notes on the piano.  An example of that portion of the code is:

        sendInstrument.InstrumentArray.Add("piano");  //name of the instrument is the first entry
        sendInstrument.InstrumentArray.Add("BrightPianoC2"); sendInstrument.InstrumentArray.Add("-25");
        sendInstrument.InstrumentArray.Add("BrightPianoC2"); sendInstrument.InstrumentArray.Add("-24");
        sendInstrument.InstrumentArray.Add("BrightPianoC2"); sendInstrument.InstrumentArray.Add("-23");
        sendInstrument.InstrumentArray.Add("BrightPianoC2"); sendInstrument.InstrumentArray.Add("-22");
        sendInstrument.InstrumentArray.Add("BrightPianoC2"); sendInstrument.InstrumentArray.Add("-21");
        sendInstrument.InstrumentArray.Add("BrightPianoC2"); sendInstrument.InstrumentArray.Add("-20");
        sendInstrument.InstrumentArray.Add("BrightPianoC2"); sendInstrument.InstrumentArray.Add("-19");
        sendInstrument.InstrumentArray.Add("BrightPianoC2"); sendInstrument.InstrumentArray.Add("-18");
        sendInstrument.InstrumentArray.Add("BrightPianoC2"); sendInstrument.InstrumentArray.Add("-17");
        sendInstrument.InstrumentArray.Add("BrightPianoC2"); sendInstrument.InstrumentArray.Add("-16");
        sendInstrument.InstrumentArray.Add("BrightPianoC2"); sendInstrument.InstrumentArray.Add("-15");
        sendInstrument.InstrumentArray.Add("BrightPianoC2"); sendInstrument.InstrumentArray.Add("-14");
        sendInstrument.InstrumentArray.Add("BrightPianoC2"); sendInstrument.InstrumentArray.Add("-13");
        sendInstrument.InstrumentArray.Add("BrightPianoC2"); sendInstrument.InstrumentArray.Add("-12");
        sendInstrument.InstrumentArray.Add("BrightPianoC2"); sendInstrument.InstrumentArray.Add("-11");
        sendInstrument.InstrumentArray.Add("BrightPianoC2"); sendInstrument.InstrumentArray.Add("-10");
        sendInstrument.InstrumentArray.Add("BrightPianoC2"); sendInstrument.InstrumentArray.Add("-9");
        sendInstrument.InstrumentArray.Add("BrightPianoC2"); sendInstrument.InstrumentArray.Add("-8");
        sendInstrument.InstrumentArray.Add("BrightPianoC2"); sendInstrument.InstrumentArray.Add("-7");
        sendInstrument.InstrumentArray.Add("BrightPianoC2"); sendInstrument.InstrumentArray.Add("-6");
        sendInstrument.InstrumentArray.Add("BrightPianoC2"); sendInstrument.InstrumentArray.Add("-5");
        sendInstrument.InstrumentArray.Add("BrightPianoC2"); sendInstrument.InstrumentArray.Add("-4");
        sendInstrument.InstrumentArray.Add("BrightPianoC2"); sendInstrument.InstrumentArray.Add("-3");
        sendInstrument.InstrumentArray.Add("BrightPianoC2"); sendInstrument.InstrumentArray.Add("-2");
        sendInstrument.InstrumentArray.Add("BrightPianoC2"); sendInstrument.InstrumentArray.Add("-1");
        sendInstrument.InstrumentArray.Add("BrightPianoC2"); sendInstrument.InstrumentArray.Add("0");
        sendInstrument.InstrumentArray.Add("BrightPianoC2"); sendInstrument.InstrumentArray.Add("1");
        sendInstrument.InstrumentArray.Add("BrightPianoC2"); sendInstrument.InstrumentArray.Add("2");
        sendInstrument.InstrumentArray.Add("BrightPianoC2"); sendInstrument.InstrumentArray.Add("3");
        sendInstrument.InstrumentArray.Add("BrightPianoC2"); sendInstrument.InstrumentArray.Add("4");
        sendInstrument.InstrumentArray.Add("BrightPianoF2"); sendInstrument.InstrumentArray.Add("0");
        sendInstrument.InstrumentArray.Add("BrightPianoF2"); sendInstrument.InstrumentArray.Add("1");
        sendInstrument.InstrumentArray.Add("BrightPianoF2"); sendInstrument.InstrumentArray.Add("2");
        sendInstrument.InstrumentArray.Add("BrightPianoF2"); sendInstrument.InstrumentArray.Add("3");
        sendInstrument.InstrumentArray.Add("BrightPianoF2"); sendInstrument.InstrumentArray.Add("4");
        sendInstrument.InstrumentArray.Add("BrightPianoF2"); sendInstrument.InstrumentArray.Add("5");
        sendInstrument.InstrumentArray.Add("BrightPianoF2"); sendInstrument.InstrumentArray.Add("6");
        sendInstrument.InstrumentArray.Add("BrightPianoC3"); sendInstrument.InstrumentArray.Add("0");
        sendInstrument.InstrumentArray.Add("BrightPianoC3"); sendInstrument.InstrumentArray.Add("1");
        sendInstrument.InstrumentArray.Add("BrightPianoC3"); sendInstrument.InstrumentArray.Add("2");
        sendInstrument.InstrumentArray.Add("BrightPianoC3"); sendInstrument.InstrumentArray.Add("3");
        sendInstrument.InstrumentArray.Add("BrightPianoC3"); sendInstrument.InstrumentArray.Add("4");
        sendInstrument.InstrumentArray.Add("BrightPianoF3"); sendInstrument.InstrumentArray.Add("0");
        sendInstrument.InstrumentArray.Add("BrightPianoF3"); sendInstrument.InstrumentArray.Add("1");
        sendInstrument.InstrumentArray.Add("BrightPianoF3"); sendInstrument.InstrumentArray.Add("2");
        sendInstrument.InstrumentArray.Add("BrightPianoF3"); sendInstrument.InstrumentArray.Add("3");
        sendInstrument.InstrumentArray.Add("BrightPianoF3"); sendInstrument.InstrumentArray.Add("4");
        sendInstrument.InstrumentArray.Add("BrightPianoF3"); sendInstrument.InstrumentArray.Add("5");
        sendInstrument.InstrumentArray.Add("BrightPianoF3"); sendInstrument.InstrumentArray.Add("6");
        sendInstrument.InstrumentArray.Add("BrightPianoC4"); sendInstrument.InstrumentArray.Add("0");
        sendInstrument.InstrumentArray.Add("BrightPianoC4"); sendInstrument.InstrumentArray.Add("1");
        sendInstrument.InstrumentArray.Add("BrightPianoC4"); sendInstrument.InstrumentArray.Add("2");
        sendInstrument.InstrumentArray.Add("BrightPianoC4"); sendInstrument.InstrumentArray.Add("3");
        sendInstrument.InstrumentArray.Add("BrightPianoC4"); sendInstrument.InstrumentArray.Add("4");
        sendInstrument.InstrumentArray.Add("BrightPianoF4"); sendInstrument.InstrumentArray.Add("0");
        sendInstrument.InstrumentArray.Add("BrightPianoF4"); sendInstrument.InstrumentArray.Add("1");
        sendInstrument.InstrumentArray.Add("BrightPianoF4"); sendInstrument.InstrumentArray.Add("2");
        sendInstrument.InstrumentArray.Add("BrightPianoF4"); sendInstrument.InstrumentArray.Add("3");
        sendInstrument.InstrumentArray.Add("BrightPianoF4"); sendInstrument.InstrumentArray.Add("4");
        sendInstrument.InstrumentArray.Add("BrightPianoF4"); sendInstrument.InstrumentArray.Add("5");
        sendInstrument.InstrumentArray.Add("BrightPianoF4"); sendInstrument.InstrumentArray.Add("6");
        sendInstrument.InstrumentArray.Add("BrightPianoC5"); sendInstrument.InstrumentArray.Add("0");
        sendInstrument.InstrumentArray.Add("BrightPianoC5"); sendInstrument.InstrumentArray.Add("1");
        sendInstrument.InstrumentArray.Add("BrightPianoC5"); sendInstrument.InstrumentArray.Add("2");
        sendInstrument.InstrumentArray.Add("BrightPianoC5"); sendInstrument.InstrumentArray.Add("3");
        sendInstrument.InstrumentArray.Add("BrightPianoC5"); sendInstrument.InstrumentArray.Add("4");
        sendInstrument.InstrumentArray.Add("BrightPianoF5"); sendInstrument.InstrumentArray.Add("0");
        sendInstrument.InstrumentArray.Add("BrightPianoF5"); sendInstrument.InstrumentArray.Add("1");
        sendInstrument.InstrumentArray.Add("BrightPianoF5"); sendInstrument.InstrumentArray.Add("2");
        sendInstrument.InstrumentArray.Add("BrightPianoF5"); sendInstrument.InstrumentArray.Add("3");
        sendInstrument.InstrumentArray.Add("BrightPianoF5"); sendInstrument.InstrumentArray.Add("4");
        sendInstrument.InstrumentArray.Add("BrightPianoF5"); sendInstrument.InstrumentArray.Add("5");
        sendInstrument.InstrumentArray.Add("BrightPianoF5"); sendInstrument.InstrumentArray.Add("6");
        sendInstrument.InstrumentArray.Add("BrightPianoC6"); sendInstrument.InstrumentArray.Add("0");
        sendInstrument.InstrumentArray.Add("BrightPianoC6"); sendInstrument.InstrumentArray.Add("1");
        sendInstrument.InstrumentArray.Add("BrightPianoC6"); sendInstrument.InstrumentArray.Add("2");
        sendInstrument.InstrumentArray.Add("BrightPianoC6"); sendInstrument.InstrumentArray.Add("3");
        sendInstrument.InstrumentArray.Add("BrightPianoC6"); sendInstrument.InstrumentArray.Add("4");
        sendInstrument.InstrumentArray.Add("BrightPianoC6"); sendInstrument.InstrumentArray.Add("5");
        sendInstrument.InstrumentArray.Add("BrightPianoC6"); sendInstrument.InstrumentArray.Add("6");
        sendInstrument.InstrumentArray.Add("BrightPianoC6"); sendInstrument.InstrumentArray.Add("7");
        sendInstrument.InstrumentArray.Add("BrightPianoC6"); sendInstrument.InstrumentArray.Add("8");
        sendInstrument.InstrumentArray.Add("BrightPianoC6"); sendInstrument.InstrumentArray.Add("9");
        sendInstrument.InstrumentArray.Add("BrightPianoC6"); sendInstrument.InstrumentArray.Add("10");
        sendInstrument.InstrumentArray.Add("BrightPianoC6"); sendInstrument.InstrumentArray.Add("11");
        sendInstrument.InstrumentArray.Add("BrightPianoC6"); sendInstrument.InstrumentArray.Add("12");
        sendInstrument.InstrumentArray.Add("BrightPianoC6"); sendInstrument.InstrumentArray.Add("13");
        sendInstrument.InstrumentArray.Add("BrightPianoC6"); sendInstrument.InstrumentArray.Add("14");
        sendInstrument.InstrumentArray.Add("BrightPianoC6"); sendInstrument.InstrumentArray.Add("15");
        sendInstrument.InstrumentArray.Add("BrightPianoC6"); sendInstrument.InstrumentArray.Add("16");
        sendInstrument.InstrumentArray.Add("BrightPianoC6"); sendInstrument.InstrumentArray.Add("17");
        sendInstrument.InstrumentArray.Add("BrightPianoC6"); sendInstrument.InstrumentArray.Add("18");
        sendInstrument.InstrumentArray.Add("BrightPianoC6"); sendInstrument.InstrumentArray.Add("19");
        sendInstrument.InstrumentArray.Add("BrightPianoC6"); sendInstrument.InstrumentArray.Add("20");
        sendInstrument.InstrumentArray.Add("BrightPianoC6"); sendInstrument.InstrumentArray.Add("21");
        sendInstrument.InstrumentArray.Add("BrightPianoC6"); sendInstrument.InstrumentArray.Add("22");
        sendInstrument.InstrumentArray.Add("BrightPianoC6"); sendInstrument.InstrumentArray.Add("23");
        sendInstrument.InstrumentArray.Add("BrightPianoC6"); sendInstrument.InstrumentArray.Add("24");

