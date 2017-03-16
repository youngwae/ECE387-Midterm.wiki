Below is a basic schematic of how to connect the ultrasonic sensor to an arduino uno microcontroller.

![schem](https://i.stack.imgur.com/Q4EqR.png)

The ultrasonic sensor has four pins: Trig, Echo, VCC, and GND. VCC gets connected to the 5V pin of the arduino and GND goes to one of the ground pins. The trig and echo pins each go to their own digital I/O pins on the arduino.

This was the basic setup for my project. I added three LEDs and a piezo speaker to my circuit. Each component was grounded and got its power supply from a digital I/O pin on the arduino when that particular output was to be written high. 