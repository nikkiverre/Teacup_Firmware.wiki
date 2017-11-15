![Alt Text](images/20140718_115752.jpg)
 

Yay, I finally got the wires/connectors today and it was time to get the party started...
 
 
 
 
 


The Brain Swap Continues
![Alt Text](images/20140718_182257.jpg)
 
I know, it's still a bit messy.... but it's a beautiful mess because it's all color coded. I finished hooking up the rest of the stuff on to our Teensy. The other day, I mentioned that I tested each individual motor and made sure that it moved. Today, I attached all the motors at the same time and made sure they moved as well. Yesterday, I talked about calibrating the steps per unit metric and today I wanted to add on a bit more to that. I will talk about this in a bit.
 
![Alt Text](images/20140718_182301.jpg)
 
 
 
 
 
 
 
 
 
As a reminder, here is a reference for the Pololu stepper drivers we are using: Pololu - A4988 Stepper Motor Driver Carrier. I learned today that the key to a smoother movement of the stepper motor is to add micro-stepping. If you look under the "Step and (microstep) Size" from the Polulu link above, you will notice this useful diagram:
 
![Alt Text](images/Untitled (2).jpg)
In the picture below, I've highlighted where you can find MS1, MS2, and MS3 on the RAMPS board. For example, if you want quarter microstepping, just place a jumper ![Alt Text](images/Mini-Jumper.jpg) on MS2 for the respective stepper driver on the RAMPS.
![Alt Text](images/ms1.jpg)

The original brain that came with the Ordbot used 1/16 microstep which is why I noticed yesterday that the old movement was a lot smoother than the Teensy/Teacup movement. Well, now it was about to get fixed. Teacup doesn't allow you to go above 40,000 steps per meter. So, we went with quarter Stepping. So remember the calculation from my last blog??
The number of steps per meter = (steps per revolution / number of pulley teeth / belt pitch) *  1000
                                                   =  (      200                    /       18                           /   2.0       )  *  1000
                                                   =   5.5 steps per mm or 5555 steps per meter
 
Since we chose quarter stepping, we multiply 200 by 4, That becomes:
The number of steps per meter = (steps per revolution * microstep / number of pulley teeth / belt pitch) *  1000
                                                   =  (  200  *  4                /       18                           /   2.0 )              *   1000
                                                   =   22.2 steps per mm or 22,222 steps per meter

After making these changes, there was a significant improvement in how the motors moved... a lot smoother. So you take 360 degrees and divide it by the step angle (.9, 1.8, etc) and then multiply by the driver  microstep (half is multiply by 2, eighth microstep is multiply by 8, 1/16 microstep is multiply by 16 and so on...) That gives you the total number of motor steps per revolution. And there you have it.
 
 
After all the motors moved well, I tried connecting the temperature sensors. The readings on Repetier Host said the extruder temperature and the print bed temperature was 0 degrees which didn't make sense because when we used the original brain of the Ordbot the readings were around 22 degrees Celsius for the extruder temperature and the print bed temperature on Repetier. So, something is off and next step is to look into fixing the temperature readings. I have the rest of the wires hooked on Teensy and the RAMPS board. I still haven't calibrated the extruder motor, so once the temperature sensors get going, that will be the next thing on my to-do list.
 

Next week, I need to figure out the temperature stuff and start 3D printing with the Teacup/Teensy3.1 brain!!!!!
 
Until next time...