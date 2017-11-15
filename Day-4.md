![Alt Text](images/gousa.jpg)
 


So the good news is Team USA advanced to the next round in the World Cup.. and well the bad news is there is still not much progress with the stepper motors... But really though, we should just focus on the good news for now. Go USA!!
 
 
I wanted to take a moment and explain the setup a bit more clearly and maybe you guys will catch something that I missed.
 
 
 


But a couple of things to check out first:
 
1) For those who are not familiar, if you want to print something with a 3D printer, one of the ways is that you need to create a 3D model of the thing you wish to print by using a Computer Aided Design (CAD) tool. That 3D model is then translated into an STL file and is sent to the 3D printer. But lucky for us, there are many free sites on the web that offer pre-made 3D models and STL files. One of those sites is called [Thingiverse - Digital Designs for Physical Objects](https://www.thingiverse.com/), where you can find pre-made models made by other users. All you need to do is download the stl files and print.
![Alt Text](images/thingiverse.jpg)
 
You can find pre-made 3D models for cell phone cases, boxes, T-rex skulls, jewelry, jump ropes, and even 3D printer parts so you can make more 3D printers... the list goes on. I would recommend checking it out, it's pretty fun to look through all the cool 3D models that people are making.
 
 
2) **Repetier Host** is a program that allows you to control your 3D printer. When you open up Repetier, you can load your STL file, connect to your 3D printer controller, and print your 3D model. You can download Repetier Host for free from http://www.repetier.com/download/. Repetier also allows you to send commands to your 3D printer controller that can make the 3D printer motors move.
 
![Alt Text](images/Repetier4.jpg)
 
 
I am very new to Repetier Host and I need to look into more... I would read this: [Repetier-Host Documentation | Repetier Software](https://www.repetier.com/documentation/repetier-host/). It gives a few short steps and explains a little bit more on what Repetier does. I actually loaded the Marlin code onto the Teensy board and tried connecting to Repetier Host and tried moving the stepper motors using the GUI above but I had no luck. That's when I took a step back and just tried running the example program on the Teensy as shown here: [Stepper Arduino Library, connecting Stepper Motors to Teensy](https://www.pjrc.com/teensy/td_libs_AccelStepper.html). Again, no luck. I will need to keep looking into that.
 


### Now for the setup

 
![Alt Text](images/setup.jpg)
This is simple example program I am using from https://www.pjrc.com/teensy/td_libs_AccelStepper.html:
 
![Alt Text](images/arduino.jpg)
 
Instead of supplying  Vdd of the stepper driver from Vin of the Teensy (connected to Vusb), I supplied the 3.3V from the output of the Teensy regulator (see above). I confirmed that using this supply worked by reverting back to the setup of just using the Teensy and the stepper driver on a breadboard (and the stepper motor spinned). I also used a multimeter to check that step and direction pins from the Teensy were making connection with the stepper driver through the RAMPS board. I did the same thing with the stepper driver output signals (2A, 2B, 1B, 1A). So we know that those connections are being made. I powered 12 V to the RAMPS board through the green block header inputs 3 and 4. I confirmed that Vmotor was receiving 12 Volts. Also, I confirmed Vdd of the stepper driver was 3.3V supplied from the Teensy regulator.

I measured the current that the stepper motors were drawing from the 12V power supply. When I just used the Teensy and the stepper driver on the breadboard, the stepper motor would draw ~125 mA while the motor was spinning. When I checked on the RAMPS board, it was only drawing less than 1 mA, so maybe that's why the motor is not spinning when I added the RAMPS board (thanks to a follower for the suggestion). 

I also posted this on the [PJRC Forum ](https://forum.pjrc.com/threads/26015-3D-Printer-Software-with-Teensy-3-1?p=50006#post50006) as well.. there are a couple of people on there with RAMPS boards who are willing to try a similar setup to mine. Hopefully, I can discuss with them further and figure out what's going on.


Tomorrow, the stepper motor investigation continues...
 
I also wanted to thank you guys for following along.
 
Until next time...

Blog Post created by Nikki Verreddigari on Jun 26, 2014