![Alt Text](images/tcup.jpg)
 
 
Teacup
I managed to get Teacup compiled! All we need to do is to test it out with the Ordbot 3D printer. I plan on pushing the code to GitHub and I'll provide that link later.
 
Just to refresh your minds.... I started off with the Teacup code from [Traumflug/Teacup_Firmware at teensy3 · GitHub](https://github.com/Traumflug/Teacup_Firmware/tree/teensy3)
 
In the previous blog, I mentioned I got a bunch of errors from usb_serial.c. I raised an issue on GitHub and I was told by one of the collaborators to just remove the file and after that it compiled. The code on GitHub right now was meant for Teensy 3.0 and we are using the Teensy 3.1 board so I wanted to port that code over to Teensy 3.1. On the forum, I was pointed to this site [PaulStoffregen/cores · GitHub ](https://github.com/PaulStoffregen/cores) to help me do this. Luckily, Paul has made it super easy to port over from Teensy 3.0 to Teensy 3.1. Teensy 3.0 has mk20dx128 processor and Teensy 3.1 has a mk20dx256 processor. So, anywhere there's mk20dx128, I either replaced or added it with mk20dx256. The changes were pretty simple. I modified the makefile, config.h, arduino.h and added from PJRC Teensyduino Core libraries, I pulled in mk20dx256.ld, kinetis.h, mk20dx128.c, and mk20dx128.h. Here it is: [Traumflug/Teacup_Firmware at teensy3.1 · GitHub](https://github.com/Traumflug/Teacup_Firmware/tree/teensy3.1)
 

After these changes the code compiled and I loaded it on to the Teensy 3.1.
 


    Remember this setup? 
 
![Alt Text](images/teensyrip2.jpg)



 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 




![Alt Text](images/teacrep.jpg)



I tried to do the same thing again except I loaded the Teensy with the Teacup code instead of Marlin. I connected it with Repetier Host and Repetier was able to recognize the firmware as Teacup. Next, I manually controlled the X axis and the stepper motor started spinning!! You guys... again, it started spinning! I was so excited I ran over to my neighbor's cube to tell him my good news. It takes me back to my freshman year in college when I got my first A on my last calculus exam and I ran to my neighbor's dorm to share my good news... Anyway, long story short, it was exciting. I'll need to dig a little bit more into Teacup and see what else needs to be changed for Teensy 3.1. There could be more stuff to change, we'll see.




 



Tomorrow, the plan is to replace the brains of the Ordbot with our Teensy3.1 and the Teacup code loaded.
 
Until next time...