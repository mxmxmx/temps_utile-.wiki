#hardware basics

**temps_utile** is a fairly simple breakout board for teensy 3.x, focusing on **clock sequencing**. the name has no deeper significance but was stolen from **Louis Lapicque** (see: idem, 1907: Sur l'excitation par décharge de condensateurs; détermination directe de la durée et de la quantité utiles. Comptes Rendus Soc. Biol. (Paris) 62, 701-704).

the board is entirely based off on the 'ornament+crime' board (ie minus the DAC); and also somewhat inspired by the 'trigger happy' module. it's probably not how i'd design a clock module from ground up; that said, it's quite useful  ... not so much for live action but for dialling in complex clock sequences. either way, **the board features 5 digital outputs (10V), plus one 12 bit DAC output with an active output filter (~ -6/6V, suitable for audio, too). in addition, there's four bipolar CV inputs (12 bit, 10V range) as well as two digital inputs.** 

the example firmware is a **6x clock sequencer** with six independent (or interacting) channels; each channel features the following five modes:  LFSR, RANDOM, CLOCK DIVISION, EUCLIDIAN, and LOGIC. channel #4 has additional DAC modes: presently that's 'random' and 'binary', a 6 bit binary sequencer (clock output state 1: MSB, ... clock output state 6: LSB).
the four CV inputs can be assigned to modulate any parameter.
 
i drew the schematic by hand (which is to say, in pcb-view), so i don't have a proper one. sorry. but it's all generic digital module stuff; here's the basics, anyway.

- CV inputs: A3, A4, A5, A6. inverting op amp with negative offset (via trimpot). typically, the offset will be set to half the ADC range, so the inputs will be 'bipolar' (+/- 5V). (note the inputs have to be inverted in the software):

![](https://farm8.staticflickr.com/7564/15926519627_4b49ebe6d0_c.jpg)

- digital inputs: GPIO pins 0 and 1; wired as transistor switches, directly to the respective GPIO pins: collector tied to 3V3 via a series resistor; emitter to ground; the trigger signals go into the base via a 100k series resistor and 33k to ground. (pcb rev 0 says diode to ground (unlabelled) – ignore this.

- digital outputs: GPIO pins 2, 9, 10, 28, 29 --> non-inverting op amps, 1k output resistor; gain ~ 3x. 

- DAC output: onboard 12 bit DAC (A14) into multiple feedback low pass, ~ 18kHz; 1k output resistor.

- encoders: the encoders use GPIO pins 13, 15, 16 resp. 21, 22, 23; the two tact switches use pins 4 and 5.