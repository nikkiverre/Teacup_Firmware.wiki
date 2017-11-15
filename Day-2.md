Day 2

![Alt Text](images/riptee.png) 

R.I.P Teensy.... Just when I was gettin attached to this little guy, he's toast. No smoke or fire or anything, thank goodness. Just a bruised finger. Anyway, more on this later...

# **Software**:

I spent some time researching the different types of software we can use for our 3D printer engine. I decided to move forward with the Marlin code because it is more stable and has more features than the Teacup and aPrinter software that I mentioned yesterday.
![Alt Text](images/teensy31_front_pinout.png)
 
I initially noticed that I needed to make changes to 3 files: config.h, pins.h, and fastio.h. I managed to change the pin configurations in pins.h by using this handy pinout diagram (to the right) on the Teensy's website:  [Teensy 3.1: New Features.](https://www.pjrc.com/teensy/teensy31.html)
 


After making the changes, I tried to compile in the Arduino IDE and it still didn't compile. I realized there's more to modify than I initially thought. The code was intended for Arduino Mega 2560 and is heavily dependent on that. So, lucky for us, I was able to get in touch with a smart man named Paul Stoffregen. Paul is the creator of the Teensy board and he has a lot of experience with porting over code to work with the Teensy board. Here's more information about Paul: [About Paul and PJRC](https://www.pjrc.com/about/about_us.html). I posted a thread on his Forum, if you would like to follow. Turns out there were a few other users who were interested in porting over Marlin to Teensy 3.1 and were eager to help!
 
**Paul got the Marlin code to compile on the Teensy 3.1, here's his version of Marlin to work with Teensy 3.1: [PaulStoffregen/Marlin · GitHub](https://github.com/PaulStoffregen/Marlin). He changed the code to use Kinetix Flex Timer instead of the AVR timer and changed the pin configurations for the Teensy. But there's still a bit of work to do to finish porting completely.**


# **Baby  Tests:**

I plugged in my teensy and ran Paul's modified version of Marlin and no more compilation errors. So, the next baby step is for us to get a couple of stepper motors and see if they can start moving with the Marlin code.


![Alt Text](images/materials.jpg)


# Here's the setup:
![Alt Text](images/20140623_202014.jpg)


The stepper driver and the stepper motor are hooked up to the RAMPS board. **In order to see the stepper motor moving, we need to have the 'X step' and 'X dir' pins of the Teensy hooked up to the 'Step' and 'Direction' pins of the stepper driver, which is on the RAMPS board.** By the way, RAMPS stands for RepRap Arduino Mega Pololu Shield. Here's more about the RAMPS board: http://reprap.org/wiki/RAMPS_1.4#Shield_Assembly

However, the stepper motor was not moving. The problem with the RAMPS board is this: ![Alt Text](images/ramps.jpg)

There's no labeling on the back and it's hard to say what the pins are from looking at the schematic: http://reprap.org/mediawiki/images/f/f6/RAMPS1.4schematic.png

So, anyway Paul has a sample program on his site: [Stepper Arduino Library, connecting Stepper Motors to Teensy](https://www.pjrc.com/teensy/td_libs_AccelStepper.html). I followed this wiring diagram Pololu - A4988 Stepper Motor Driver Carrier, Black Edition from the stepper driver's site - https://www.pololu.com/product/2128

![Alt Text](images/wd.png)


Having only the Teensy, the stepper driver, and the stepper motor hooked up... sure enough,  ### ****we see the stepper motor moving!****
![Alt Text](images/20140624_190251.jpg)


And when we added the RAMPS board back in and ran the same sample program as above, that's when it happened... the tragic death of Teensy. But there are extra Teensy boards, so it's all good.


 

Tomorrow, I will create a reference document with the schematics of these boards and datasheets and things... I'll also continue working with the stepper motors. Let me know if you guys have any ideas.

Until next time...
 