#hardware basics

- the board is entirely based on the ['ornament+crime'](https://github.com/mxmxmx/O_C) module (ie plus clock outputs, minus the quad DAC); it is also somewhat inspired by the 'trigger happy' module. it's probably (certainly) not how i'd design a clock module from ground up; that said, it's quite useful  ... not so much for live action but for dialling in complex clock sequences. 

- either way, the board features: 
  - 5 digital outputs (10V)
  - plus one 12 bit DAC output with an active output filter (~ +/- 6V). 
  - in addition, there's four bipolar CV inputs (12 bit, 10V range) as well as 
  - two digital inputs.

- the example firmware is a **6x clock sequencer** with six independent (or interacting) channels; each channel features the following 6 modes: `CLOCK DIVISION/MULTIPLICATION`, `LFSR`, `RANDOM`, `EUCLIDIAN`, `TRIGGER SEQUENCER`, and `LOGIC`. 

- channel #4, because it's a DAC, has additional `DAC` modes: presently that's `random`, `turing`, `logistic map`, and `binary` (basically, a 5-bit sequencer (clock output state 1: MSB/bit1, ... clock output state 6: LSB/bit5)).

- the four CV inputs can be assigned to modulate resp. toggle any parameter.
 
===================

- **i drew the schematic by hand (which is to say, in pcb-view), so i don't have a proper one.** sorry. but it's all generic digital module stuff; here's the basics, anyway.

### CV inputs:

- A3, A4, A5, A6. inverting op amp with negative offset (via LM4040-5). the offset is set to half the ADC range, so the inputs will be bipolar (+/- 5V) (see [calibration](https://github.com/mxmxmx/temps_utile-/wiki/testing-&-trouble-shooting#calibrate-inputs)).

    <img src="https://c2.staticflickr.com/8/7615/27241281983_ef11708823_o.png" width="90%">.

- note the silkscreen (wrongly) says `49k9` (whereas you should use `100k` (fixed rev.1b)).
- (also note the inputs have to be inverted in the software) (also NB - **rev1 boards and later (the blue ones) use a MCP6004** instead of TL074 + bat54s).


### digital inputs: 

- GPIO pins 0 and 1; wired as transistor switches, directly to the respective GPIO pins: collector tied to 3V3 via a series resistor; emitter to ground; the trigger signals go into the base via a 100k series resistor and 33k to ground. 

    <img src="https://camo.githubusercontent.com/09a767050a158e35f9f62643195df4fe22547d04/68747470733a2f2f63322e737461746963666c69636b722e636f6d2f362f353739342f32323733393732373534335f613566376234666332385f632e6a7067" width="70%">.

### digital outputs: 

- GPIO pins 2, 9, 10, 28, 29 --> non-inverting op amps, 1k output resistor; gain ~ 3x. (rev 1 boards use pins 2, 5, 6, 7, 8, A14, to simplify wiring)

### DAC output: 

- onboard 12 bit DAC (A14) into 2x multiple feedback low pass, ~ 18kHz; 1k output resistor.

### encoders: 

- the encoders use GPIO pins 13, 15, 16 resp. 21, 22, 23; the two tact switches use pins 4 and 5.