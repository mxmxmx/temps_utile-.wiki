# firmware

- first, if you don’t have it already, you need to install arduino/teensyduino (https://www.pjrc.com/teensy/teensyduino.html). Make sure you install the latest version.
- you then need to install three [libraries](https://github.com/mxmxmx/temps_utile-/tree/master/soft/libraries): one for the encoders (**rotaryplus**); **spi4teensy3_14** and **u8g_teensy_14** to drive the display. put them in your libraries folder and restart the arduino IDE.
- once the libraries are there, you should be able to compile the temps_utile firmware; when using the blue (= rev1) boards, make sure to uncomment `#define _TEMPS_UTILE_REV` [here](https://github.com/mxmxmx/temps_utile-/blob/master/soft/temps_utile/temps_utile.ino#L21) and [here](https://github.com/mxmxmx/temps_utile-/blob/master/soft/libraries/u8g_teensy_14/u8g_teensy_14.cpp#L5)

- now upload it to your board (in "Tools" select: "Board > Teensy3.1", "CPU Speed > 96 MHz (overclock),* and your usb port). the display should come to life now: **

![](https://farm4.staticflickr.com/3845/14895548967_a5a993f94c_b.jpg)

- ( * ) in practice, **better to run the whole thing at 120 MHz**. to do so, you need to first edit the file teensy boards.txt file (on osx, the path would be: /Applications/Arduino.app/Contents/Resources/Java/hardware/teensy/boards.txt ): find the line that says "teensy31.menu.speed.120.name=120 MHz (overclock)", and remove the hash character. save and restart the arduino IDE; in the "Tools > CPU Speed" menu, select "120 MHz (overclock)". re-upload the sketch.

- ( ** ) the default setting is "clock: external" and "mode: clock division", so you should see 6 empty boxes, doing nothing. plug in a clock signal into the main clock input and (if all went well) the boxes should start blinking.