![Alt Text](images/20140812_145637.jpg)

Isn't it beautiful???? Today is super exciting because our Teensy/Teacup brain was able to finish a full print job!!!!
 
 
 
 
 

3D printing with Teensy/Teacup

![Alt Text](images/20140812_144650.jpg) ![Alt Text](images/20140812_144732.jpg)        ![Alt Text](images/20140812_145624.jpg)
 
In the last blog, I talked about how there were a lot of blobs  during the print which was preventing our Ordbot to finish a job. Here's what I tried to fix that issue:
1) I enabled LOOKAHEAD in the Teaup config file.
 
2) I changed and added some new settings in the slic3r engine.
![Alt Text](images/slicset.jpg)
Here's a manual for Slic3r: Slic3r Manual - Variable Layer Height
 
After these 2 changes, there was a significant improvement, there were less blobs but still not perfect. The printer was still pausing a lot and extruding during these pauses and creating blobs. I tried a few lines of gcode in a serial terminal and the printer wasn't pausing at all which I thought was strange! So then I googled the issue online and found that someone encountered the same thing a long time ago and someone suggested it might be a host issue. So, I switched to Pronterface (which is similar to Repetier Host.)
 
3) After changing to Pronterface, the printer wasn't pausing at all! In fact, it was going faster than ever and I think the prints came out very well!
 
The print job took about 16 mins and had around 16 layers. I took a video of one of the layers printing... Sorry about the excess glue around the space invader, I went crazy with the glue stick... need to clean up my print bed ASAP haha.




 

Here's a link to download Pronterface: kliment/Printrun · GitHub
Here's a precompiled version of Pronterface: Index of /~kliment/printrun

I also noticed that Repetier Host came out with a new version: Download Repetier Host and Firmware | Repetier Software
I'll download the new version and try it on there tomorrow and see what happens.
 
Remember our space invader prints with the original brain?? I took a picture to compare them both below. (Oops... I just noticed I misspelled "original" in the picture... never mind that!)
![Alt Text](images/20140812_145607.jpg)
 

















....and here's a glamour shot just because

![Alt Text](images/20140812_145557.jpg)





![Alt Text](images/20140812_153406.jpg)
 
![Alt Text](images/20140812_162727.jpg)
 
One of the next things on my agenda is to clean up the Teensy/RAMPS setup...
 

Errr.... maybe it should be that I clean up my desk first... nah! 





 


I am editing to add some final diagrams I have created:
 
 
 
![Alt Text](images/rampsBack1.jpg) ![Alt Text](images/rampsFront.jpg)
 

 
Please note -- Connect the enable pins to GND.
![Alt Text](images/teesnypinout.jpg)
Until next time...
 