generally speaking, it's a very easy + quick build. you can follow the values printed on the boards; no particular precautions required, **except**:

- the unlabelled 1206 parts near the bottom right should be 33k resistors** (not diodes, as the silkscreen has it).
- you can ignore the parts labelled lm4040, AREF, lm4132: none of them are needed in this kind of application.

this is how it should look with the three TL074s installed (note the two 33k resistors): 

![](https://farm9.staticflickr.com/8675/15591138404_60259cfa4e_b.jpg)

- pin headers labelled "3v3" and "clk/DAC": connect the two pins of the "3v3" header with a piece of wire (or a jumper, if you wish). also connect the two pins where it says "DAC", ie the middle and top-most hole (cf picture above) (unless you have a teensy **3.0**, in which case there's no DAC: the jumper allows to switch between the DAC and a digital output pin). 