## Introduction to Arduino w/ ESP-8266

_If you haven't, please goto:<br>_
_www.arduino.cc <br>_
_and click "Software", "Downloads", then scroll down and install the IDE._

[Presentation](https://jamesnewton.github.io/class/presentESP8266blink.html), [Source](https://github.com/JamesNewton/JamesNewton.github.io/wiki/esp8266blink)

---

### Part 1: Blink!

Learn to program an Arduino compatible ESP-8266 micro-controller to blink a lights with any pattern you can imagine. 
<br>And... **CONTROL THE WORLD!!!**

What you need:
- A PC with a USB port and micro B cable, web browser / internet, which can run the Arduino IDE (we'll help you install that)
- Know how to [work with files](http://www.teacherclick.com/winxp/t_4_1.htm), [create a folder](http://www.teacherclick.com/winxp/t_4_3.htm), Copy and Paste Files, etc...
- Know basic text editing, like copying and pasting text, etc...
- A very solid understanding that YOU are perfectly capable, and all the weird problems you run into are caused by poorly written programs, bad cables, and other random junk. 

---

## Parts

<table><tr><td>
<b>NodeMCU v1</b><br>
<a href="https://raw.githubusercontent.com/JamesNewton/JamesNewton.github.io/master/class/presentESP8266blink/NodeMCU.jpg"><img width=240 alt="NodeMCU" src="https://raw.githubusercontent.com/JamesNewton/JamesNewton.github.io/master/class/presentESP8266blink/NodeMCU.jpg"></a> </td><td>
<b>USB A to micro B cable (short)</b><br>
<img width=240 alt="Short USB A to micro B cable" src="https://raw.githubusercontent.com/JamesNewton/JamesNewton.github.io/master/class/presentESP8266blink/USBAmicroB.png">
<br><A href="http://www.adafruit.com/products/592">^</A> <A href="http://www.monoprice.com/Product/?c_id=103&cp_id=10303&cs_id=1030307&p_id=5137&seq=1&format=2">^</A>
</td></tr></table>

---

## Arduinos. Are. Everywhere.

Our world today depends on Microcontrollers like the Arduino, 
from iPods to Power Stations, Laptops to Defibrillator Paddles. 
Arduinos control most 3D printers, Quadcopters, and much more!

But how do they work? How can you use them? Can you make stuff light up, blink, throb, move, and come to life? YES! Because Arduinos can be very fun. And each part of it is easy.

This class will cover the basics, teach you to program a low cost but amazingly powerful Arduino clone, and provide you with some options for learning and doing more.

---

## What's an Arduino?

Arduino is a family of little electronic brains, starting with the UNO back in 2005, to give students an inexpensive and easy way to program. It's an open-source design with USB programming, and lots of pins for input and output (IO): digital, analog, and PWM / RC servo. A simple integrated development environment (IDE) supports C or C++ code for all the versions.

Versions are available for $5 to $80 dollars pre-assembled or as kits. You can also make your own.

http://www.instructables.com/id/20-Unbelievable-Arduino-Projects/ 

---

## ESP-8266 / NodeMCU

The ESP-8266 is a closed source device that was never intended to be an Arduino programmable unit. Hackers reverse engineered it and found a way to make it work. It not only has all the standard Arduino IO stuff, but it also has WiFi! As it, it can connect to WiFi, it can _provide_ WiFi... it can even serve web pages! Yeah, it's a _Web Server_ for $5. But it doesn't have a USB connector.

The ESP-8266 "ESP-12" version was added to an open source PCB called "NodeMCU" which adds on the USB connector, and LED, and a few other cool things. Makes it easy for us to work with it. 

http://techref.massmind.org/techref/esp-8266.htm 

---

## NodeMCU pins

<img alt="NodeMCU" src="https://raw.githubusercontent.com/JamesNewton/JamesNewton.github.io/master/class/presentESP8266blink/NodeMCU.jpg">

---

## Arduino IDE 

<a href="https://raw.githubusercontent.com/JamesNewton/JamesNewton.github.io/master/class/presentESP8266blink/ArduinoBoardsManager.png"><img width=240 src="https://raw.githubusercontent.com/JamesNewton/JamesNewton.github.io/master/class/presentESP8266blink/ArduinoBoardsManager.png" align="right" style="align: right;"></a>Download the IDE (Integrated Development Environment) from:<BR>
https://www.arduino.cc/en/main/software <br>
And install it on your PC. If it's taking too long, we can install it quickly via USB FLASH drive.

Once it's installed, start it, and update the boards:
- Click `File`, `Preferences` and go to `Additional Board Manager URLs`

- Copy in: <br>`http://arduino.esp8266.com/stable/package_esp8266com_index.json`

<a href="https://raw.githubusercontent.com/JamesNewton/JamesNewton.github.io/master/class/presentESP8266blink/ArduinoBoardManager.png"><img width=240 src="https://raw.githubusercontent.com/JamesNewton/JamesNewton.github.io/master/class/presentESP8266blink/ArduinoBoardManager.png" align="right" style="align:right;"></a>

- Click `Tools`, `Board: (whatever)` and `Boards Manager`. Let it load, then search for "esp8266", click it and install it. 

<img width=320 src="https://raw.githubusercontent.com/JamesNewton/JamesNewton.github.io/master/class/presentESP8266blink/ArduinoBoardsESP8266.png">

---

## NodeMCU, I choose YOU!

Click `Tools`, `Board: (whatever)` again and change it to `NodeMCU 1.0 (ESP-12E Module`

Set the `Upload Speed:` to `115200`

The `Port:` should be greyed out, or it should show something that isn't right, since we haven't connected the device.

The rest should default correctly. Check that it looks like this:

<img width=590 src="https://raw.githubusercontent.com/JamesNewton/JamesNewton.github.io/master/class/presentESP8266blink/ArduinoBoardManager.png">


---

## First Program!

Click `File` / `Examples` / `01.Basics` / `Blink`

Scroll down to the bottom:
````
// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(LED_BUILTIN, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(1000);                       // wait for a second
  digitalWrite(LED_BUILTIN, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);                       // wait for a second
}
````
Try reading through that and guess what it will do. Hint: The delay is expressed in 1/1000 of a second. 

---

## Programming!

Plug in the NodeMCU via the USB cable to your computer. Wait for a while to make sure the computer see's the unit and installs the driver for it. That should happen automatically. 

Now check the `Tools` menu to see if the `Port:` setting has changed. The new port is your NodeMCU so select that if it isn't already. If it doesn't show up, please ask for help.

Click `Sketch` / `Upload` or press Ctrl+U or click the Arrow icon next to the Check icon at the top of the editor window.  

---

