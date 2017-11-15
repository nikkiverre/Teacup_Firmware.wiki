   Hey guys, just wanted to give a few updates!
 
![Alt Text](images/20140807_103404.jpg) ![Alt Text](images/20140805_160955.jpg)
 
![Alt Text](images/20140805_160658.jpg)



I am very close to getting the teensy/teacup brain working. So far, I've been able to run a print but I need still to do some tweaking to the software. I ran into a couple of issues with the extruder motor when I first tried to print:
     1) Whenever I extruded manually, the filament would come out fine (see to the left). But when I tried to print, the extruder would retract for some reason and it made the filament come out of the printer. I started using relative distances for extrusion instead of absolute and this seemed to fix that problem. The command "M83" is used for relative distances for extrusion and the command "M82" is used for absolute distances for extrusion. You can choose this setting in the Repetier Host/Slic3r settings:
 ![Alt Text](images/Untitled (3).jpg)

     2) The next main issue I came across was that the filament wouldn't extrude properly when I ran a print job. This could be the result of a few things: 1) there's filament stuck in the nozzle 2) the print bed isn't leveled  or 3) the temperature isn't hot enough. After doing hours of experimentation, I finally got teensy/teacup 3d printer to print but I shortly came across the next error which I am still trying to figure out.

     3) The problem I am having now is that it extrudes too much filament in some cases which causes excess blobs in the corners. Every time a run a print job, the axes pause frequently at different movements and when these "pauses" happen, the extruder motor keeps spinning and extruding filament, so the object gets more filament than it should (say in corners for example) and then on the next layer, the print messes up. I should have taken a picture but I totally forgot! I'll update it tomorrow once I get one. So, I am currently tweaking Teacup to get it to have smoother transitions so I can have a cleaner print. I am also looking into Marlin now that I have Teacup somewhat working. More to come, stay tuned!

 
![Alt Text](images/20140804_122118 (1).jpg)
What do you think of how the Ordbot looks these days...? I know it looks a bit messy but I plan on cleaning it up 

A couple of links I've been using and are useful:
1) for G codes - http://reprap.org/wiki/G-code
2) for Calibration - http://reprap.org/wiki/Calibration
 
 
 
 
 
 
 
 
 
 
Tomorrow, more tweaks to Teacup and will start looking into Marlinl
 
 
Until next time...