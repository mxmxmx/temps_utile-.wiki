# build it

  ![rev1b](https://c2.staticflickr.com/8/7298/27267559846_d7a3503ed5_b.jpg)

### PCBs:

- [pcbs/panels](https://pushermanproductions.com/?s=temps&post_type=product)

### BOM:

- [BOM](https://github.com/mxmxmx/temps_utile-/wiki/BOM_rev1b) (for rev 1.c, rev1.b, rev1)
- note this doesn't include part #s for the breakable, round/machine pin [headers](http://www.ebay.com/itm/Single-Row-40Pin-2-54mm-Round-Male-Pin-Header-gold-plated-machined-J8-/301747757572) and [sockets](http://www.ebay.com/itm/3Pcs-Single-Row-40Pin-2-54mm-Round-Female-Pin-Header-gold-plated-machined-H-/301723646399). re knobs: options include [sifam](https://www.thonk.co.uk/shop/intellijel-style-knobs/) (w/ "encoder caps"), [rogan 2s](https://www.thonk.co.uk/shop/make-noise-mutable-style-knobs/), and [cliff K85](https://www.google.com/search?q=CL17094) (+ suitable [cap](https://www.google.com/search?q=CL1709761)).

### component overlay (bottom):

- jumpers high-lighted (in blue), **red**: ignore/don't populate:

  - [silkscreen (rev 1c)](https://c2.staticflickr.com/6/5496/30800012525_cc549c4281_o.png)
  - [silkscreen (rev 1b)](https://c1.staticflickr.com/9/8308/29333605105_8c8f4682f6_o.png) (pictured above) 
  - [silkscreen (rev 1)](https://c1.staticflickr.com/9/8359/29278157182_c8d4f41d98_o.png) 

- in case of doubt, check the [change log](https://github.com/mxmxmx/temps_utile-/wiki/change-log).

### notes:

- generally speaking, it's a very easy + quick build. you can follow the values printed on the board, **except**:

  - **ignore** the pads labelled `29`, and (if present) `79L05` and `LM4040-3`; none of this is required. the `LM4040-5` _is_ required. 
 - if you have a pre-**rev.1b** PCB, as per BOM **use 100k where it says 49k9** (around the MCP6004): see below.

- other than that, **no** particular precautions. **that said, make sure to look at the notes below re:**
  - OLED pins/aluminium panels (these shouldn't **touch** !).
  - jumper(s).
  - DAC output range.

### DAC output range:

- using the default resistor values, the DAC output will be roughly bipolar, 9VPP, swinging around 0V (-4.5V / 4.5V). that's a vestige, kind of, from when i planned to add LFOs etc (which i didn't). so, if you'd prefer a more positive output range (output #4 is used a clock output, after all, most of the time / in most modes), you'll have to change the offset. to do this, swap the `3k9` resistor — the one above the NPN transistors (nearby a/the 470n cap) — for `10k`; this will shift up the range to -2V / 7.25V. ie, this one:

  ![](https://c1.staticflickr.com/5/4197/34785149090_436e731558_k.jpg)

- note: if you do this, the code, which defaults to bipolar, doesn't know. you'll have to **re-compile the code** with `#define MOD_OFFSET` (in TU_options.h).

### populate:

- this is how things should look with the all the parts installed. note the socket for the teensy with **extra hole** for the DAC pin (1x14 + 1x14 + 1 **extra pin**):

  ![](https://c1.staticflickr.com/9/8024/28780789953_da5ab1b639_b.jpg)

- pin header labelled `clk/DAC`: connect the two pins where it says `DAC`, ie the middle and top-most hole (cf picture above).

- the second jumper (simply use wire) goes between the **square** pin and the middle pin (NB: jumper entirely removed in rev 1c, so don't worry about it).

### jacks: 

- the jacks share the ground pad, facing each other:

  ![](https://c1.staticflickr.com/9/8501/29231809101_80c88501ed_b.jpg)

### encoders: 


- NB: previous PCB revisions had holes that were too small for the lugs; in case you have such a PCB, just snip off the lugs: 

  ![](https://c1.staticflickr.com/9/8854/28533473560_6080e36b2e_c.jpg)

- **rev1.c** has wider holes, so the encoders will fit just fine:

  ![](https://c2.staticflickr.com/6/5776/30822238106_bb68443097_b.jpg)

- either way you'll need a bunch of washers so that things line up nicely with the jacks.

### OLED: 

- use a **low profile socket**. you'll have to trim the pins somewhat (or replace the header) so as to make things fit / line up with the other components (ie jacks, encoders):

  ![](https://c1.staticflickr.com/1/572/32512469312_22f4a74eb5_h.jpg)

- if your OLED refuses to sit properly, a suitably sized spacer (~ 6mm) will help:

  ![](https://c1.staticflickr.com/9/8309/28203377893_d7731be7c8_c.jpg)

- if using an aluminium panel, **make sure the OLED pins don't touch the panel!** (ie cut them flush with the pcb)!

### finally. prepare the teensy: 

- **you have to cut one trace**, to separate V_USB and the external/eurorack PSU. this is the trace: 

  ![](https://c1.staticflickr.com/3/2344/32793071366_c3c8b2a7dd_b.jpg)

-  PCB versions **prior to version rev.1b**: these lack a suitable external pull-up to override the LED, so the onboard teensy SMD LED **needs** to be removed for right encoder switch to work properly. in most recent versions, the `10k` resistor right next to the teensy 3v3 pin takes care of that. for older versions: don't worry, your teensy will be ok, the LED is entirely superfluous. you can easily identify the LED, it's near pin 14/A0. just snip it off with the tip of your iron. **if you have a pcb labelled `rev 1.b` or `rev 1.c`, this is no longer required** (as noted).

### spacer:

- to improve the mechanical stability, it makes sense to use a spacer (10mm, 3M) in between panel and PCB: 

  ![](https://c1.staticflickr.com/9/8245/29402485655_84a6fdc4e6_b.jpg)

- (in the picture, i cheated, because i ran out of 10mm spacers; but you get the idea).

### done:

- with [black matte PCB panel](http://oscillosaurus.com/shop/tempsutile-pcb-panel/):

  ![](https://c1.staticflickr.com/9/8119/29115877290_81e5fc2658_c.jpg)

