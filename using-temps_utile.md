# basic usage:

### editing channels:

- select the channel (1-6) you want to edit by pressing the tact switches to the right of the display (+/-). 
- mode parameters are edited with the right encoder; you can move the cursor bar by pressing the encoder and change the parameter values by turning it.
- the clock mode is selected with the left encoder, ie push the encoder to select a mode. the active mode is indicated with a little dot to its right, eg `LFSR•`. 
- the modes/parameters should be fairly self-explanatory. here's an example: clock channel 5 in LOGIC mode; here channel 1 and channel 3 are XOR'ed, pulse-width is 12 ms:
 
```
LOGIC•  _________  ch # 5

pulse_w _________ 12
type: ___________ XOR
op1: ____________ 1
op2: ____________ 3
```
- channel 4 has an additional mode: `DAC`

### assigning CV inputs and clock source (internal/external):

- long press the top bottom, that'll take you to the CV page:

```
cv#1 -- >  -  - 
cv#2 -- >  -  - 
cv#3 -- >  -  - 
cv#4 -- >  -  - 
clk source:   EXT
```

- where cv#1 is the top left input, cv#2 top right, etc. 
- the CV sources/destinations are assigned as follows: select an input channel by pushing the encoders (left: up, right: down). choose a clock channel by turning the left encoder, eg, assign CV input #2 to clock channel 3:

```
cv#1 -- >  -  - 
cv#2 -- >  3  - 
cv#3 -- >  -  - 
cv#4 -- >  -  - 
clk source:   EXT
```

- the parameters are assigned with the right encoder; what destinations are available will depend on the channel mode. assuming clock channel 3 is in LFSR mode, we can assign CV input #2 to modulate, say, tap2:

```
cv#1 -- >  -  - 
cv#2 -- >  3  t_2 
cv#3 -- >  -  - 
cv#4 -- >  -  - 
clk source:   EXT
```

- assignments are cleared either by selecting destination `-`, by changing the destination channel (ie using the left encoder), or by changing the channel mode (in the main menu). each CV input can be assigned to only one channel/parameter; that could be changed in the firmware but the menu will need to become more complex, too. 

- the last entry is for choosing the clock source (use the right encoder). the mode will default to whatever was active before powering down.

### using the internal clock source:

- long press the upper button (next to the display). go to `clk source:  EXT`, and turn the right encoder to choose  
`clk source:  INT`
- the tempo is changed by long pressing the lower button. the display will now say something like:
`1/4 ___________ 120 (BPM) `; use the right encoder to adjust the BPM value, the left encoder to adjust the division (1/4, 1/8, 1/16). max values are 320 BPM (1/4, 1/8) resp 200 BPM (1/16) 

- if clock source = EXT, nothing particular will happen when long pressing the button; the clock interval will be displayed `220 (ms)` for a few seconds.