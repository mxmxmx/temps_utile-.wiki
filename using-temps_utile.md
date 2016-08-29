# basic usage (TU_rev):

![](https://c1.staticflickr.com/9/8473/29240234035_b316791547_o.png)


### editing channels:

- select the channel (1-6) you want to edit by turning the **left** encoder. 
- mode parameters are selected and edited with the **right** encoder; double-click to edit. double-click again to exit edit-mode.
- the first parameter is the main clock mode. it defaults to the basic `MULT`, though division/multiplication and pulse-width are available across modes. other parameters are specific to a given mode. channel 4 has an additional mode: `DAC`

### assigning CV inputs and clock source (internal/external):

- **CV mapping:**
  - long press the `down` bottom, that'll take you to the CV page; assign CV channel # by selecting the destination, then the source (`CV1`-`CV4`)
  - assignments are cleared either by specifically selecting destination `-`, or by long-pressing the `down` bottom (when on CV page) -- that'll clear all CV mappings in that channel)
- **clock sources:**
  - long press the `up` bottom, that'll take you to the screensaver page; now long-press the `up` bottom to slave all channels to the internal clock. a `BPM` setting will appear, where you can adjust the tempo. the default tempo is given in quarter notes, which can then be divided down or multiplied.
  - alternatively, you can assign individual channels to either `TR1`, `TR2`, or `INT` (the internal timer) by adjusting the channel parameter `clock source`
  - long press the `down` bottom on the `BPM` page will reset all channels to `TR1`.

### brief run down of the modes/settings:

#### `MULT`
|available parameters | range | note |
| --- | --- | --- |
| `pulse-width` | echo, 1ms, 2ms, ..., 254ms, 50% | echo: duty cycle reflects incoming clock, 50% = 50% duty cycle|
| `multiplier` | /8, /7, .... x7, x8 | - |
| `clock source`| TR1, TR2, INT, none | - |
| `reset/mute`| RST1, RST2, none, =HI2, =LO2| reset divider, or sequencer/euclidian; mute outputs when TR2 high (or low)|