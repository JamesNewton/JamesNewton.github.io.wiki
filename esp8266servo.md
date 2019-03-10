### Arduino w/ ESP-8266, Part 2: Move!

[Presentation](https://jamesnewton.github.io/class/presentESP8266servo.html), [Source](https://github.com/JamesNewton/JamesNewton.github.io/wiki/esp8266servo)

---

### Servos

The shaft of a servo will move to a position that matches the width of the pulse it is sent. A pulse of 1mS will rotate the shaft all the way in one direction, and a pulse of 2mS will move to the other end. A 1.5mS pulse will center the shaft. You can send a pulse about 50 times a second. But the Arduino system does all that for you.

What's in a servo?<br>
https://www.youtube.com/watch?v=ZZhuD78BLDk

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/d/d3/Micro_servo.jpg/320px-Micro_servo.jpg">

---

### Connection
To connect a servo, you need three pins:
1. Ground (brown or black wire)
2. Power (5 to 6 volts, on the red or center wire)
3. Pulses from a GPIO pin on the Arduino. (usually a yellow or orange wire)

<img src="https://static.rcgroups.net/forums/attachments/3/4/6/5/1/a821838-98-servo.jpg">

---

### Header

To connect a servo to the NodeMCU, we can use these 3 row by 4 headers:<br>
https://www.mouser.com/ProductDetail/200-TSW10407TT (the picture is wrong, it has 3 rows)<br>
And solder them on. To learn to solder, we can [solder up a maker badge](https://docs.google.com/presentation/d/1PdBjzb4A0RuLg10d29H5ZrAgNqG1oetHvpUq_SITPqM/pub?start%3Dfalse%26loop%3Dfalse%26delayms%3D3000&sa=D&usg=AFQjCNG7XusvFwx13Mc821p9Z7W2RIwNiA&slide=id.p)

1. Solder the bottom row to the D0-D3 pins on the NodeMCU. 
2. Solder a red wire to each pin in the center row and the other end to the "Vin" pin.
3. Solder a black wire to each pin in the top row and the other end to a "GND" pin.

P.S. For the standard Arduino, or anything with female headers, you can use this hack instead:<br>
https://www.youtube.com/watch?v=Zf5mRlO-N38

---

### Code
Starting with your blink code (File / Save as..., give it a new name), at the top, add:
````
#include <Servo.h> //Bring in the servo library
Servo myServo; //deliberately 
````
In your setup() add:
````
 myServo.attach(D0); // attaches the servo on D0
````
In the loop() change the analogWrite lines to:
````
myServo.write(i);
````
Note: If you have a HIGHEST value change it from 1023 to 180 and LOWEST to 0. Servos can only go to 180 degrees.

---