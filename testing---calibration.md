#testing:

###basic functions:

- check the **basic functions** first: power up the module and **patch a clock signal into the main clock input**: 

    - the display should **track** the incoming clock and you should see the incoming clock passed on to each of the six clock outputs.
    - the 5 digital outputs should be outputting **~10V** pulses, output #4 (= DAC channel) should be outputting **~6V** pulses. 
    - if you can't see the module responding at all, chances are something is wrong with the clock input. check your soldering around the NPN transistors. if individual outputs fail, check your soldering around the two TL074s.
 
###tact switches:

- now test the **two tact switches** next to the display: push the top button: the main menu page should show. push it again: this should take you to the next channel (2, 3, 4, etc). pushing the lower button should select the previous channel. now long press / hold the top encoder: you should enter the CV menu; long pressing the lower button will take you to the clock display/screen saver. when external clock mode is selected, a line saying `xxx (ms)` will light up for a few seconds, displaying the interval in between successive clocks (in milliseconds).

###encoders:

- next, test **the encoders**: enter the main menu by pushing any button. turn the right encoder: the value of the first parameter `p_w` should change. push the right encoder: things should advance to the next menu item (`clock division`). pushing again will select the next main item (`inv.` [ = inverted]), etc. now turn the left encoder, the channel mode that's displayed (top left of the display) should change; push the encoder to select a mode: a little dot should appear indicating the mode is active. if the right encoder switch doesn't respond, make sure you've removed the SMD LED on the teensy!

###DAC:

- testing the DAC: in the menu, select channel #4 and with the left encoder select the mode that says `DAC`. in parameters: select `RND` and set `mult` to 31 ( `mult.` is a scaling factor). patch the DAC output (see below) into a suitable module or use a voltmeter: you should see the voltage change on every incoming trigger (roughly 0-6V).

#calibration:

- now, test/adjust the **CV inputs**, **DAC** offset, and the reset clock input. you'll need: a DMM.

- first, power up the module while **keeping the left encoder pushed down** (keep pushing for about 3 seconds). on the display, you should see something like: 

  ```
  cv1 --> xxx
  cv2 --> xxx
  cv3 --> xxx
  cv4 --> xxx
  ```
- where `xxx` is some value `0 < xxx < 1023`; they might flip every now and then, but shouldn't fluctuate wildly. 

- **with the trim-pot on the back, adjust the value until xxx says `512` (roughly).** if one or several values is/are seriously off, check your soldering around the topmost op amp (the MCP6004 one in vicinity of the teensy). 

- if done, push the right encoder. you'll see another page saying:

   ```
   DAC --> 0.0v
   adjust code:  1650

   ... use R encoder
   ```

- this is to adjust the **DAC offset** = the clock/logic low level. using the encoder (R), trim the DAC code (default = `1650`) until you can see **0v** at output 4 (= DAC channel) or some value **slightly less than 0v** (using the digital multimeter.)

- when done, push the right encoder again: you'll see `CLK2 --> OFF` on the display. this is just to test the 'reset' input is working: patch a clock signal into the second/lower clock input. the display should now toggle between `CLK2 --> OFF` and `CLK2 --> CLK`. if not, check your soldering around the NPN transistors.

- push the right encoder once more to save the settings and return to the main menu.

![](https://farm8.staticflickr.com/7507/15596042193_41b4ac302b_b.jpg)