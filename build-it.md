# build it

  ![rev1b](https://c2.staticflickr.com/8/7298/27267559846_d7a3503ed5_b.jpg)

###BOM:

- [BOM](https://github.com/mxmxmx/temps_utile-/wiki/BOM_rev1b) (for rev1.b, rev1)
- note this doesn't include part #s for the breakable, round/machine pin [headers](http://www.ebay.com/itm/Single-Row-40Pin-2-54mm-Round-Male-Pin-Header-gold-plated-machined-J8-/301747757572) and [sockets](http://www.ebay.com/itm/3Pcs-Single-Row-40Pin-2-54mm-Round-Female-Pin-Header-gold-plated-machined-H-/301723646399). re knobs: options include [sifam](https://www.thonk.co.uk/shop/intellijel-style-knobs/) (w/ "encoder caps"), [rogan 2s](https://www.thonk.co.uk/shop/make-noise-mutable-style-knobs/), and [cliff K85](https://www.google.com/search?q=CL17094) (+ suitable [cap](https://www.google.com/search?q=CL1709761)).

###component overlay (bottom):

- jumpers high-lighted (in blue), **red**: ignore/don't populate:

  - [silkscreen (rev 1b)](https://c1.staticflickr.com/9/8308/29333605105_8c8f4682f6_o.png) (pictured above) 
  - [silkscreen (rev 1)](https://c1.staticflickr.com/9/8359/29278157182_c8d4f41d98_o.png) 

- in case of doubt, check the [change log](https://github.com/mxmxmx/temps_utile-/wiki/change-log).

###notes:

- generally speaking, it's a very easy + quick build. you can follow the values printed on the board, **except**:

  - ignore the pads labelled `29`, `79L05`, and (if present) `LM4040-3`; none of this is required. the `LM4040-5` _is_ required. (†)
 - if you have a pre-**rev.1b** PCB, as per BOM **use 100k where it says 49k9** (around the MCP6004): see below.

- other than that, **no** particular precautions. **that said, make sure to look at the notes below re:**
  - OLED pins/aluminium panels (these shouldn't **touch** !).
  - jumpers (you need two).
  - teensy **pin 13**: the **SMD LED** must be removed when used with PCBs **prior** (!) to version rev.1**b**; details below. 

- (†) (to generate the negative offset, rather than use a LM4040-5, you _could_ **alternatively** install a -5V regulator (TO-92) where it says `79L05` (PCB top), **but not both**! (of course). **IF** using a 79L05 (SEVEN-**NINE**-OH-FIVE) regulator instead of LM4040-5, you also have to **leave off** the 1k resistor marked with a `*` (!)). 

###populate:

- this is how it should look with the all the parts installed. note the socket for the teensy with extra hole for the DAC pin (1x14 + 1x14 + 1 **extra pin**):

  ![](https://c1.staticflickr.com/9/8024/28780789953_da5ab1b639_b.jpg)

- pin header labelled `clk/DAC`: connect the two pins where it says `DAC`, ie the middle and top-most hole (cf picture above) (unless you have a teensy **3.0**, in which case there is no DAC: the **jumper** serves the purpose of switching output #4 between the DAC and a digital output pin (29)). 

- the second jumper (simply use wire) goes between the square pin and the middle pin:

  ![](https://c2.staticflickr.com/8/7402/27853510605_0b9edeca70_k.jpg)

- and as mentioned above, use 100k where it says `49k9`. (if it says -- silkscreen fixed in rev.1b)
- NB: in the above picture, a 79L05 was used (hence the unpopulated `1k*` and `lm4040` pads). as per BOM, use 1k + LM4040.

###jacks: 

- the jacks share the ground pad, facing each other:

  ![](https://c1.staticflickr.com/9/8501/29231809101_80c88501ed_b.jpg)

###encoders: 

- if using the Bourns ones, they're **not tall enough**. you have to solder them onto the top side of the board, so that they line up with the jacks:

  ![](https://farm8.staticflickr.com/7481/15840079890_d7bf79a39f_b.jpg)

###oled: 

- use a **low profile socket**. you'll have to trim the pins somewhat (or replace the header) so as to make things fit / line up with the other components (ie jacks, encoders):

  ![](https://c2.staticflickr.com/2/1656/26451997170_da7bf6df1c_c.jpg)

- if using an aluminium panel, **make sure the OLED pins don't touch the panel!** (ie cut them flush with the pcb)!

###finally. prepare the teensy: 

- **you have to cut one trace**, to separate V_USB and the external/eurorack PSU. this is the trace: 

  ![](http://www.teensypi.com/wp-content/gallery/teensy3-0/teensy3_0cut.png)

-  PCB versions **prior to version rev.1b**: these lack a suitable external pull-up to override the LED, so the onboard teensy SMD LED **needs** to be removed for right encoder switch to work properly. in most recent versions, the `10k` resistor right next to the teensy 3v3 pin takes care of that. for older versions: don't worry, your teensy will be ok, the LED is entirely superfluous. you can easily identify the LED, it's near pin 14/A0. just snip it off with the tip of your iron. **if you have a pcb labelled `rev 1.b`, this is no longer required** (as noted).

### spacer:

- rev1/1b:  to improve the mechanical stability, it makes sense to use a spacer (10mm, 3M) in between panel and PCB: 

 ![](https://c1.staticflickr.com/9/8245/29402485655_84a6fdc4e6_b.jpg)

- (in the picture, i cheated, because i ran out of 10mm spacers; but you get the idea).

### done:

  ![](https://c1.staticflickr.com/9/8119/29115877290_81e5fc2658_c.jpg)

- with [black matte PCB panel](http://shop.oscillosaurus.com/product/tempsutile-black-matte-pcb-panel/)