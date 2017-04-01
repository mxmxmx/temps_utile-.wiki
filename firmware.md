# TU_rev firmware

- revised firmware based on the [**Ornaments & Crimes**](https://github.com/mxmxmx/O_C/wiki/Ornaments-and-Crimes-extended-firmware) engine/UI framework, written by Patrick Dowling (aka pld), and adapted for temps utile. 
- if you'd prefer not to compile any code, but just upload the firmware and be done with it, use the [teensy loader app](https://www.pjrc.com/teensy/loader.html), and **go here: [.hex](https://github.com/mxmxmx/temps_utile-/releases)**
- alternatively, you can ... 

# compile the firmware (yourself):

### step 1): get the arduino IDE + teensy add-on

- if you don’t have it already, you need to install the [arduino IDE](https://www.arduino.cc/en/Main/Software) as well as the [teensyduino add-on](https://www.pjrc.com/teensy/td_download.html). Make sure you install **up to date** versions. (at the time of writing, that's arduino 1.8.1 and teensyduino 1.**35**, respectively). 

- with an eye to **step #2** below, when prompted during teensyduino installation procedure, choose to install the optional teensy **library** called **ADC**.

### step 2): install ADC library

- if you don't have it already (see above - it comes with teensyduino), you have to install this additional [library](https://github.com/pedvide/ADC). 

- an easy way to do so is by downloading the .zip file from github, then add it via the "library manager": 

  `Sketch` > `Include Library` > `Add .ZIP Library`

- or clone the repo (with git) and put the folder in your libraries folder.

### step 3): clone or download the firmware source code repository to your computer
- clone from https://github.com/mxmxmx/temps_utile- or download [.zip](https://github.com/mxmxmx/temps_utile-/archive/master.zip)

### step 4): compile

- once the libraries and the source code are in place, you should be able to **compile** the temps_utile firmware: 
  - open the file called **t_u_REV.ino**. 
  - **NB:** when compiling the firmware for the older/yellow PCB version (the one with a TL074), you have to **uncomment** the line that says `#define _TEMPS_UTILE_REV_0` (in **TU_gpio.h**).
  - now make sure you:

      - 1) select `Teensy 3.2/3.1` in `Tools > Board`. and 
      - 2) select `120MHz optimzed (overclock)` in `Tools > CPU Speed`.
      - 3) select `Faster`(= o2) in `Tools > Optimize`.  

- compile and download to your board (if you've cut the usb trace (which you should, just to be on the safe side), the module needs to be powered from your eurorack PSU): the display should come to life now.

- proceed to [Calibration](https://github.com/mxmxmx/temps_utile-/wiki/testing---calibration)