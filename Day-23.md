 
 
 
Hey guys, I'm back from mentoring kids this past week and I picked up where I left off!
 
 
 



# Temperature and the Heater

I calibrated the thermistors using the guide provided in **ThermistorTable.h**:
  1. Measure the actual resistance of the resistor. It's "nominally" 4.7K,
  but that's ± 5%.
  2. Measure the actual beta of your thermistor:
  http://reprap.org/wiki/MeasuringThermistorBeta
  3. Generate more table entries than you need, then trim down the ones
  in uninteresting ranges.
 
There is a script called **TemperatureLookup.py** which generates a thermistor lookup table. It will look something like this:

`./createTemperatureLookup.py --r0=100000 --t0=25 --r1=0 --r2=4555 --beta=4092 --max-adc=1023`

***
  
### where

  _r0=... thermistor rating where # is the ohm rating of the thermistor at t0 (eg: 10K = 10000)_

  _t0=... thermistor temp rating where # is the temperature in Celsuis to get r0 (from your datasheet)_

  _beta=... thermistor beta rating.  see http://reprap.org/bin/view/Main/MeasuringThermistorBeta_

  _r1=... R1 rating where # is the ohm rating of R1 (eg: 10K = 10000)_

  _r2=... R2 rating where # is the ohm rating of R2 (eg: 10K = 10000)_

  _num-temps=... the number of temperature points to calculate (default: 20)_

  _max-adc=... the max ADC reading to use. if you use R1, it limits the top value for the thermistor circuit, and thus the possible range of ADC values_
 
***

  In the **config file**, I configured the extruder temperature sensor like this:

  `DEFINE_TEMP_SENSOR(extruder,  TT_THERMISTOR,  AIO0,   THERMISTOR_EXTRUDER)`

  >G Code: M105 in a serial terminal returns the extruder and print bed temperature.
   
When I hooked up the extrude temp sensor, I initially kept seeing 196 C on the serial terminal and Repetier Host. When I disconnected the extruder sensor, I still kept seeing that. Whether the temp sensor was connected or not, I kept seeing random high temperatures, so I figured the thermisor wasn't even being registered. After some experimentation, I decided to hook up the print bed temperature sensor as well. I configured it like this:

`DEFINE_TEMP_SENSOR(bed,  TT_THERMISTOR,  AIO1,   THERMISTOR_BED)`

All the sudden, the print bed sensor was showing 20 C!!!!!! I used my hair dryer to heat up the print bed and the temperature change was being registered accurately! So it would show T: 0 B : 20.2 in the serial terminal. But the weird part was that the print bed temperature would still show as 20 C even when I disconnected the sensor. But when I disconnected the extruder temp sensor, then print bed would show as 0 C.

At one point, I disconnected the print bed temp sensor again. I had configured the extruder temp sensor to A101 in Teacup but I hooked it up to A1O0 on the Teensy board and I started seeing the correct temperatures on Repetier Host! Then I got to thinking that perhaps somewhere in the code, the pins get changed. So I looked into it and found this: [Teacup_Firmware/analog_ARM.c at teensy3.1 · Traumflug/Teacup_Firmware · GitHub](https://community.nxp.com/external-link.jspa?url=https%3A%2F%2Fgithub.com%2FTraumflug%2FTeacup_Firmware%2Fblob%2Fteensy3.1%2Fanalog_ARM.c%23L28). It seems like Teacup does redefine the pins from the config file. That's why when I hooked up the temp sensor to AIO1, it wasn't reading anything although configured that pin in Teacup but when I hooked it up to AIO0, it was reading all the sudden. So, after I confirmed the temp sensors were working, I hooked up the heater and tested it out!

   >G Code: M104 Sxx in a serial terminal sets the Extruder heater to xx temperature. 

 
* **If your extruder motor is going the opposite way... then invert the direction of the extruder through E_INVERT_DIR in the config file.**


I attached the Extruder Heater to D10 on the RAMPS board:
![Alt Text](images/rampsFront.jpg)
 
D10 routes to the back of the RAMPS board and pin 22 (PWM output) of the Teensy connects to that... I've updated the picture with the Extruder Heater
![Alt Text](images/rampsBack1.jpg)
After I hooked up the heater, I checked to make sure the heater was working properly. I was able to heat it up to 200 C and extrude some filament!! I still need to calibrate the extruder motor a little bit more and hook up the print bed heater.





Tomorrow, I hope to finally get a 3D print using our Teensy brain... keeping my fingers crossed!
 

Until next time...