![Alt Text](images/its-friday.jpg)




Happy Friday everybody!
 




### **The Stepper Motor Saga - finally solved**

We were finally able to figure out what was causing the stepper motors to not spin... thanks to the followers and their good eyes. It turns out the Enable pin on the stepper driver is active low but on the RAMPS board there's a pull-up resistor on the Enable pin to Vdd. So the stepper driver was disabled unless we grounded the enable pin. After we connected the enable pin of the stepper driver to ground, the stepper motor started spinning! Glad that mystery is solved... and now we can move on to the 3D printer controller software.
 
 
**### Marlin**

I started looking into Marlin again. Just to refresh your minds, Paul Stoffregen - the Teensy board creator, modified the existing Marlin code to compile for Teensy 3.1. But there's still some more work to do to get the full features working with Teensy 3.1. But for now, I loaded the Marlin code onto the Teensy board and connected using Repetier Host (I mentioned this yesterday) and Repetier Host is able to recognize the board! There are some parts of the Marlin code that we haven't changed for Teensy 3.1 yet such as the temperature feature. Repetier Host seems to be getting hung up on that and there is a button called "ok" and when you press it, Repetier gets past being stuck and allows you to control the stepper motor via the GUI. I am using the GUI on Repetier Host now to talk to the stepper motors... It looks like the stepper motor is responding - it's vibrating but not really spinning yet but it's something for now.
 
 
Monday, I will continue to work on getting Marlin on Teensy and look for some 3D printer mechanical parts to order.
 
Have a great weekend!
 
Until next time...