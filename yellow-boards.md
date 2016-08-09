notes for rev.0 PCBs:

- just **ignore** the parts labelled `LM1432`, `AREF`, and `lm4040-3`; they're not needed. also ignore the jumper labelled `3v3` pad right above the `LM1432` footprint.

- for the four diodes at the **bottom** of the board, use **33k** or if you have any, use a Schottky diode ('minimelf'), either will protect the transistors from too much V_ebo. 

- the quad op amp is a **TL074**; the four sot-23 parts in vicinity to the teensy are bat54s (mouser # 78-BAT54S-G3-08). you have to connect the pads that say `28` and `29 `to the eponymous **SMD pads on the bottom of the teensy** (which is a bit of a nuisance, which is why i've changed that in the revised version) 

- **other than that, you can follow the build guide for the later version**. the only thing to keep in mind is that, when compiling the firmware, you have to comment out the lines that say `#define _TEMPS_UTILE_REV` (in temps_utile.ino and u8g_teensy_14.cpp or, if you want to try the dev firmware, in TU_gpio.h)[/quote]