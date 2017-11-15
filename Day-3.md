Not too many updates for today...
 
**Testing**

I have attached a reference document that includes the pin outs and schematics of the RAMPS board, Teensy 3.1, stepper driver, and stepper motors (should be able to find it at the bottom).
So anyway, I continued testing the stepper motors from yesterday and still no luck...
 
Here is the setup again:
![Alt Text](images/teensyrip2.jpg)
I have the stepper driver and the stepper motor hooked up to the RAMPS board. I connected 12V to the RAMPS board to power 'Vmot' of the stepper driver. I also connected X step and X dir from the Teensy board (pin 3 and pin 6) to the header on the RAMPS board where those signals are routed form the stepper driver. I have Vin from the Teensy connected to Vdd on the RAMPS board and also GND from Teensy to GND on RAMPS. When I powered both the USB on the Teensy and the 12 volts from the power supply, I couldn't see the stepper motor spin.

So not too sure what's going on there.. still need to look into it tomorrow. 
 
 
Printer Mechanical Parts
Also, I started looking into how we can actually build the structure of the printer. There's SO many great resources online on how to go about this. I found a few:
1) Kossel -- http://reprap.org/wiki/Kossel
2) Persa i3 -- http://reprap.org/wiki/Prusa_i3_Build_Manual
3) Mendel 90 – http://reprap.org/wiki/Mendel90_Build_Manual
 
The Kossel is a delta based printer and has a website that provides all of the bill of materials and you can purchase the parts, which is neat! However, I read that as a beginner, the x y z based printer types such as the Persa or the Mendel might be easier to do than the delta based printer. I will need to look into it more and see which parts I can order. You guys are more than welcome to suggest which one we should look into.
 
 
Tomorrow, I need to continue working on getting the stepper motors to run.
 
Until next time...