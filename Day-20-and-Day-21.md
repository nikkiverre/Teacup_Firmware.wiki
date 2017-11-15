    I wanted to give a few updates real quick about the endstops.
 
![Alt Text](endstop.jpg)
Endstops
 
So yesterday and the day before, I began testing out the endstops and ran into some issues. First, I mentioned in the last blog that they were moving in the opposite directions. In the config file, I had pull ups enabled and after I commented that out, the endstops started moving in the correct direction. However, the endstops weren't being recognized by the axes because they would hit the endstop and instead of stopping, they would try to keep going. I measured the voltage across the {X,Y,Z}_MIN pins on the endstops when the endstop is not triggered and it was reading 5V and when I manually pushed the endstop, it went down to 0.1 V, which makes sense. Remember in the last blog I said I tried the M119 command to get the endstop status in Repetier Host but it didn't return anything? Well, for the past couple of days, I've been talking to the creator of Teacup (Traumflug -- I don't know his real name, that's his GitHub name)and to the creator of the Teensy version of Teacup (drf5n) and one of them suggested I ditch Repetier Host or another host for debugging and try the serial terminal instead. It was a good suggestion, I suggest you try the same thing for debugging. Anyway, so I started to use Tera Term for debugging now and when I type in M119, I actually get an output this time. When I ran the M119 command in the serial terminal, it tells me the endstops are always open regardless of whether they are pushed or not. So, seems like the software isn't picking up the mechanical change. drf5n and I noticed that there are some macros in Teacup that were converted from AVR to ARM like SET_INPUT but READ wasn't converted. So that could be one issue.  Traumflug suggested perhaps the pin configuration is off or maybe I need to step down the voltage from 5 to 3.3V. I need to look into the software a bit more.
 

Tomorrow, more tweaking and testing!

Until next time...