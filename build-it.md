generally speaking, it's a very easy + quick build. you can follow the values printed on the boards; no particular precautions required, **except**:

- the unlabelled 1206 parts near the bottom right should be 33k resistors** (not diodes, as the silkscreen has it).
- you can ignore the parts labelled lm4040, AREF, lm4132: none of them are needed in this kind of application.

this is how it should look with the three TL074s installed (note the two 33k resistors): 

![](https://farm9.staticflickr.com/8675/15591138404_60259cfa4e_b.jpg)

- pin headers labelled "3v3" and "clk/DAC": connect the two pins of the "3v3" header with a piece of wire (or a jumper, if you wish). also connect the two pins where it says "DAC", ie the middle and top-most hole (cf picture above) (unless you have a teensy **3.0**, in which case there is no DAC: the jumper serves the purpose of switching output #4 between the DAC and a digital output pin). 

- jacks: the jacks share the ground pad, facing each other:

![](https://farm8.staticflickr.com/7523/15841583607_9831411ac0_b.jpg)

- encoders: if using the bourns ones, they're not tall enough. you have to solder them onto the top side of the board, so that they line up with the jacks:

![](https://farm8.staticflickr.com/7481/15840079890_d7bf79a39f_b.jpg)

- oled: use the upper header (the lower one is for the adafruit one, which i've never tested) and use a low profile socket; you'll have to trim the pins somewhat so as to make things fit / line up with the other components (ie jacks, encoders):

![](https://farm8.staticflickr.com/7508/16027321145_e3c8ff81c2_b.jpg)

- finally. prepare the teensy: **you have to cut one trace** AND **remove the onboard SMD LED**, otherwise the button that's attached to pin 13 won't work. (don't worry, your teensy will be ok). the LED is really largely superfluous. this is the trace: 

![](http://www.teensypi.com/wp-content/gallery/teensy3-0/teensy3_0cut.png)

- you can easily identify the LED, it's near pin 14/A0. just snip it off with the tip of your iron.


- fitting the teensy: in addition to the 2x14 sockets/pin headers **we need to connect 3 further signals to the pads labelled "dac", "28" and "29" respectively**. since it's just 3 signals, i'd just use three little pieces of wire; solder it to the SMD pads first, then to the board (the teensy will come off easily for other uses by just snipping them off or desoldering them):

    (1) the "dac" pad connects to teensy pin A14

    (2) pad "28" connects to teensy pin 28 (smd pad on the bottomside of the teensy)

    (3) pad "29" connects to teensy pin 29 (ditto) 

for reference, here's the teensy pinout:

 ![](https://farm8.staticflickr.com/7580/16195612296_5fd11cb067_c.jpg)

and a close up: 

![](https://farm8.staticflickr.com/7462/16213654775_9d6beed5d4_b.jpg)

- finally, here's the fully populated board (note the orientation of the teensy: the usb is facing outwards):

![](https://farm8.staticflickr.com/7491/15593813353_7c59ec946c_b.jpg)
