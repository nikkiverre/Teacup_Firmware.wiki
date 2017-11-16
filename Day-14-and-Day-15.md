![Alt Text](images/brainSwap.jpg)
 
 



I began the process of switching out the Ordbot's controller with our Teensy 3.1/Teacup controller. I started out by just testing one motor at a time and made sure that they moved with Teacup running on Teensy. More on this below...






### The Brain Swap
 
Here is a super useful and awesome diagram I found on http://reprap.org/wiki/RAMPS_1.4
![Alt Text](images/ramps1.4.jpg)

Here's a pin out I made for our Teensy 3.1 using Paul's original pin out from PJRC:
 
![Alt Text](images/teesnypinout.jpg)

          
Here's a mapping between the RAMPS and Teensy 3.1:
 
![Alt Text](images/mapping.jpg)
![Alt Text](images/rampsBack1.jpg)
 
 
 
 
I'll come with a better picture later once I get a chance...
 

So using the above, I connected each of the X, Y, Z, and Extruder motors to the Teensy board and sure enough they all move one at a time with the Teacup firmware! I am waiting for some jumpers/wires/connectors to get delivered so I can neatly attach the wires to our Teensy but until then, this is what I am gonna work with... Once I get the appropriate materials, I can hook all of the components at the same time and see if it works.

![Alt Text](images/20140716_161223.jpg)   ![Alt Text](images/20140716_161257.jpg)    ![Alt Text](images/20140716_161308.jpg)
 
 
 


Tomorrow and this week, I'll need to finish up moving the Teensy3.1 to the Ordbot and also need to clean up the Teacup Teensy 3.1 code on github.
 
Until next time...