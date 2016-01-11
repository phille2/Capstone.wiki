#General Arduino Discussion

##January 11, 2016

###Bike Calculations
Use counter to measure revolutions. Simulated with square wave to represent bike revolutions. Every rising edge add to counter.

Distance calculations:
Every revolution is diameter*pi distance traveled. With known wheel size, can use this to find trip distance. 
Can give us time, using arduino time functions. [See Arduino Time Library here.](http://playground.arduino.cc/code/time)

###SD Card
Can use SD card to store data from a period of time, ie store last hour of data. Also use as a buffer before sending data to android. 


###Power Calculations
Power calculations:
Get power generated (for total power and sustainability)
Get current battery levels (good diagnostic information)