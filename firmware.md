# TU_rev firmware

- revised firmware based on the [**Ornaments & Crimes**](https://github.com/mxmxmx/O_C/wiki/Ornaments-and-Crimes-extended-firmware) engine/UI framework, written by Patrick Dowling (aka pld), and adapted for temps utile. 

# compiling the firmware:

### step 1): get the arduino IDE + teensy add-on

- if you don’t have it already, you need to install the [arduino IDE](https://www.arduino.cc/en/Main/Software) as well as the [teensyduino add-on](https://www.pjrc.com/teensy/td_download.html). Make sure you install **up to date** versions. (at the time of writing, that's arduino 1.6.8/1.6.9 and teensyduino 1.30, respectively). 

- with an eye to **step #2** below, when prompted during teensyduino installation procedure, choose to install the optional teensy **library** called **ADC**.

### step 2): install ADC library

- if you don't have it already (see above - it comes with teensyduino), you have to install this additional [library](https://github.com/pedvide/ADC). 

- an easy way to do so is by downloading the .zip file from github, then add it via the "library manager": 

  `Sketch` > `Include Library` > `Add .ZIP Library`

- or clone the repo (with git) and put the folder in your libraries folder.

### step 3): overclock

- NB: as of teensyduino 1.30, the option `120 MHz optimized (overclock)` is enabled by default; so the edits to boards.txt described below are no longer necessary.

- now, prepare to **overclock**. (overclocking is required to increase the SPI clock to 30MHz / make the firmware run properly). 

- to do so, find the file called **boards.txt**. on OSX, it lives in your Arduino.app folder: 

   `/Applications/Arduino.app/Contents/Java/hardware/teensy/avr/boards.txt `

  - (the path will be slightly different on linux or windows systems, of course).

  - now, **uncomment the line** that says: 

    `teensy31.menu.speed.120opt=120 MHz optimized (overclock)` 

  - (while you're at it, you may also want to change the optimization level: **-o2**)

    `teensy31.menu.speed.120opt.build.flags.optimize=-O2`

- restart the arduino IDE.

### step 4): clone or download the firmware source code repository to your computer
- clone from https://github.com/mxmxmx/temps_utile-/tree/devdev_DIV [will eventually be master]
  
### step 5): compile

- once the libraries and the source code are in place, you should be able to **compile** the temps_utile firmware: 
  - open the file called **t_u_REV.ino**. 
  - **NB:** when compiling the firmware for the older/yellow PCB version (the one with a TL074), you have to **comment out** the line that says `#define _TEMPS_UTILE_REV` (in **TU_gpio.h**).
  - now make sure you:

      - 1) select `Teensy 3.2/3.1` in `Tools > Board`. and 
      - 2) select `120MHz optimzed (overclock)` in `Tools > CPU Speed`.

- compile and download to your board (if you've cut the usb trace (which you should, just to be on the safe side), the module needs to be powered from your eurorack PSU): the display should come to life now.

- proceed to [Calibration](https://github.com/mxmxmx/temps_utile-/wiki/testing---calibration)