# build it

  ![rev1b](https://c2.staticflickr.com/8/7298/27267559846_d7a3503ed5_b.jpg)

###notes:

- generally speaking, it's a very easy + quick build. you can follow the values printed on the board (simply use 470n for the one cap labelled 330n (silkscreen fixed in rev 1.**b**)); other than that, no particular precautions are required. **though make sure to look at the notes below re:**
 
  - OLED pins/aluminium panels (these shouldn't **touch** !).
  - teensy **pin 13/LED**: the onboard teensy SMD LED **needs** to be removed for things (the respective button) to work properly (fixed in rev 1.**b**).

- you can ignore the pads labelled `29`, `AREF`, `lm4040-3` and `79L05`; none of this is required.

- the `lm4040-5` **is** required; it generates the -5V offset. see [here](https://github.com/mxmxmx/temps_utile-/wiki/hardware-basics#cv-inputs) (you _could_ alternatively install a TO-92 `79L05` (pcb top), **but not both**! (of course). **IF** using a 78L05 regulator, you also have to leave off the 1k resistor marked with a `*` (!))

###silkscreeen:

- here's the [silkscreen](https://c2.staticflickr.com/2/1577/26061693643_5ea36db7e7_o.png) (bottom) for orientation (rev 1). (rev 1b is basically identical) 

###populate:

- this is how it should look with the all the parts installed. note the socket for the teensy with extra hole for the DAC pin (1x14 + 1x14 + 1x1):

  ![](https://c2.staticflickr.com/6/5674/24024281022_fa87d75097_k.jpg)

- pin header labelled `clk/DAC`: connect the two pins where it says `DAC`, ie the middle and top-most hole (cf picture above) (unless you have a teensy **3.0**, in which case there is no DAC: the jumper serves the purpose of switching output #4 between the DAC and a digital output pin). 

###jacks: 

- the jacks share the ground pad, facing each other:

  ![](https://farm8.staticflickr.com/7523/15841583607_9831411ac0_b.jpg)

###encoders: 

- if using the Bourns ones, they're **not tall enough**. you have to solder them onto the top side of the board, so that they line up with the jacks:

  ![](https://farm8.staticflickr.com/7481/15840079890_d7bf79a39f_b.jpg)

###oled: 

- use a **low profile socket**. you'll have to trim the pins somewhat (or replace the header) so as to make things fit / line up with the other components (ie jacks, encoders):

  ![](https://c2.staticflickr.com/2/1656/26451997170_da7bf6df1c_c.jpg)

- if using an aluminium panel, **make sure the OLED pins don't touch the panel!** (ie cut them flush with the pcb)!

###finally. prepare the teensy: 

- **you have to cut one trace** AND -- pre revision 1.b -- **remove the onboard SMD LED**, otherwise the button that's attached to pin 13 won't work. (don't worry, your teensy will be ok). the LED is entirely superfluous. this is the trace: 

  ![](http://www.teensypi.com/wp-content/gallery/teensy3-0/teensy3_0cut.png)

- you can easily identify the LED, it's near pin 14/A0. just snip it off with the tip of your iron.

