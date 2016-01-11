#General Arduino Discussion

##January 11, 2016

###Bike Calculations
Use counter to measure revolutions. Simulated with square wave to represent bike revolutions. Every rising edge add to counter.

Distance calculations:
Every revolution is diameter*pi distance traveled. With known wheel size, can use this to find trip distance. 
Can give us time, using arduino time functions. [See Arduino Time Library here.](http://playground.arduino.cc/code/time)

Energy Calculation:
Work Done/Watts: Watts is Kg*m^2/s^3, all data we have if weight is entered (weight being user weight plus bike weight). This won't be entirely accurate, since there is a ton of variables that could adjust things, but should be a good approximate.

###SD Card
Can use SD card to store data from a period of time, i.e store last hour of data. Also use as a buffer before sending data to android. 


###Power Calculations
Power calculations:
Get power generated (for total power and sustainability)
Get current battery levels (good diagnostic information)

###Arduino Lights
We need to get turn lights working with interrupts. Also need to try and get it working with actual lights and switches.

Brake lights? How? Maybe some kind of switch on the brake line? Maybe motion sensor?

Head lights: Hardcoded switch for sure. Also smart switch. Light sensor, or based off time of day.