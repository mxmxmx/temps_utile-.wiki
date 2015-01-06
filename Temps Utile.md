6 x clock generator. based around teensy 3.1:



![](https://raw.githubusercontent.com/mxmxmx/temps_utile-/master/panel/temps_utile_panel_layout.png)

**- 2 clock inputs (ext. clock; reset)**

**- 4 CV inputs (bipolar, assignable to any parameter)**

**- 6 clock outputs (5 digital, 1 DAC (12 bit))**

**- 5 modes, selectable per channel (params / channel):** 

- clock division (pulse-width, divisor, inverted)

- LFSR (pulse-width, length, tap1, tap2)

- random (pulse-width, N, inverted)

- euclidian (pulse-width, N (length), K (fill), offset)

- logic (pulse-width, mode (AND, OR, XOR, NAND, NOR), op1, op2)

- DAC (channel #4 only): random, binary (+/- 5 volts))

25 mm Depth