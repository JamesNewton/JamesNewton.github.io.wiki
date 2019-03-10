### Arduino w/ ESP-8266, Part 1: Blink!

[Presentation](https://jamesnewton.github.io/class/presentESP8266servo.html), [Source](https://github.com/JamesNewton/JamesNewton.github.io/wiki/esp8266servo)

---

### Servos

---

### Header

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
Note: If you have a HIGHEST value change it from 1023 to 180 and LOWEST to 0
---