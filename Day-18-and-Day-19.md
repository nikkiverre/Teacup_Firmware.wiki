![Alt Text](images/tutorial-settings.jpg)
 
 
 
 
 
 
 
 
 
 
I live and breathe 3D printer settings these days... More below
 
 
 
 
 
 


![Alt Text](images/temp.jpg)
# Temperature Calibration 

In the last blog, I talked about calibrating the steps per unit for each X, Y, Z motors. These past couple of days, I was looking into calibrating the extruder thermistor on the Ordbot. If you look under ThermistorTable.h in Teacup, you'll notice a table of values. There's also an explanation on how to re-calibrate the table of values for your thermistor. Here is what it says there:
 
You may be able to improve the accuracy of this table in various ways.

   **1. Measure the actual resistance of the resistor. It's "nominally" 4.7K, but that's ± 5%.**

   **2. Measure the actual beta of your thermistor: http://reprap.org/wiki/MeasuringThermistorBeta**

   **3. Generate more table entries than you need, then trim down the ones in uninteresting ranges.**

In either case you'll have to regenerate this table with **createTemperatureLookup.py**, which requires python, which is difficult to install on windows.
 
In the config.h file, you need to define which temperature sensor you are using. Since I am using a thermistor, I defined TEMP_THERMISTOR in the config.h file. The problem that I am running into calibrating this thermistor is that I can't really get the thermistor out of the Ordbot. In the link mentioned in ThermistorTable.h on calibrating the thermistor values, you are supposed to basically measure the resistance of the thermistor in room temperature and then at a hot temperature and calculate the beta value and so on... But I can't really do that right now without taking a few things apart so I need to figure something out with that one. This is last piece to the puzzle... once this is figured out, there's not much to do but print.
 
### Endstops
 
Here's an updated diagram with the endstops included:
 
![Alt Text](images/rampsBack1.jpg)
 
Here's a refresher of the Teensy pinout:
![Alt Text](images/teesnypinout.jpg)
 
On the RAMPS board, the endstops are located here:
![Alt Text](images/endstops.jpg)
 
X MIN, Y MIN, and Z MIN on the Ordbot:
 
![Alt Text](images/endst.jpg)
 
 
There's a way to check for how the endstops are configured on your 3D printer using Repetier Host. If you manually send the M119 command, it will tell you whether your endstops are high or low and if they are MIN or MAX. Using the original brain of the Ordbot, I typed in M119 and it showed that it was using X MIN : L, Y MIN: L, Z MIN:. When I pressed the Z endstop (switch) and typed M119 again, it showed X MIN : L, Y MIN: L, Z MIN: H -- which makes perfect sense. But when I used the Teensy brain and did the same thing, Repetier Host didn't return anything. It seems that the endstops are not even registered but I am not quite sure why yet. After I hooked up the endstops on the RAMPS and Teensy, I tried them out and there were moving in the opposite direction of the endstops. When I say go home on X, it moves away from the endstop instead of towards it. This can be fixed if I mess around with the settings some more.
 
Tomorrow, more tweakings.
 
Until next time...