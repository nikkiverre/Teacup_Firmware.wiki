Have you guys ever wondered what the flu virus looks like or what it feels like to hold a human brain? Well check this out http://3dprint.nih.gov/ ...I found this website that was launched by the National Institutes of Health and it has so many free 3D models related to Science and medical data. You can find a free 3D model of a hemoglobin, the West Nile virus, a shoulder, or a foot, you name it.

![Alt Text](images/brain.jpg)  ![Alt Text](images/flu.jpg)
![Alt Text](images/down.jpg) 

How cool is that?!? I have a feeling kids in the future are gonna have a whole new way of learning Science in schools... All you have to do is choose what you want and click download and print.  Maybe for my next 3D print, I'll print the lumbar spine.
 
 
So anyway... today, I experimented with some settings in Repetier Host and it printed so much better than yesterday!


### 3D Printing and Testing

Here are the settings I changed to get it 3D printing a lot better than yesterday. If look under the Slicer tab, you should see a "Configure" button and that's where these settings are.
 
![Alt Text](images/slicer4.jpg)
I changed the nozzle diameter from 0.5 to 0.4 mm because I found out the nozzle on the Ordbot was 0.4 mm.
 
 
![Alt Text](images/slicer3.jpg)
I changed the first layer height from 0.4 to 0.35 mm because the layer height cannot be larger than the nozzle diameter.
 
![Alt Text](images/slicer1.jpg)
I also changed the filament diameter from 3.0 mm to 1.75 mm. I set Extruder first layer temperature to 205 and the other layers to 195 Celsius. I set the printbed temperature to 80 degrees Celsius.

And....
 
![Alt Text](images/20140708_133807.jpg)   ![Alt Text](images/20140708_133826.jpg)
 
 
Much better, huh?!
 
 
There are still some settings that we can change to make it even more perfect but I think it's looking pretty great for now... I don't even have to prop him up against something; he can stand up on his own!

There's couple of other important things worth mentioning I think... In the Manual Control tab, you should see Feedrate and Flowrate.
 
![Alt Text](images/repetier3.jpg)
The Feedrate is the rate at which the print head moves and the Flowrate is rate at which the printer filament extrudes.

After a little bit of more fine tuning, we can start taking the existing controller out and start attaching our own Teensy 3.1 3D printer controller.
 

**Getting Teacup to compile**
 
Unfortunately, I didn't have as much time as I would have liked to work on this today. I decided to ditch Arduino IDE for compiling and chose the terminal instead.
 
First thing I had to do was set -std=c99 in the Makefile.
 
Then I got an error that ATOMIC_END was undeclared. I tracked it down... in memory_barrier.h, line 62, ATOMIC_START was declared instead of ATOMIC_END. So, I replaced ATOMIC_START with ATOMIC_END.
 
Then I got about a 100 errors of undeclared constants and variables from usb_serial.c. Need to look into it later tonight.

Tomorrow, I plan on experimenting with the 3D printer a bit more and compiling Teacup/aPrinter.

Until next time...