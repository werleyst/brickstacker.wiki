This project makes use of an Arduino Uno, Arduino Mega, Adafruit 32x32 LED Matrix, and Adafruit “Music Maker” shield. The Arduino Uno is paired with the Adafruit 32x32 Matrix, and the Arduino Uno is paired with the Adafruit “Music Maker” Shield. 

The Adafruit “Music Maker” shield can be powered by the arduino, plugged into the computer. The LED Matrix will need an external power supply connected. I used the 5V 4A switching power supply from Adafruit, found here:
https://www.adafruit.com/product/1466

The Setup of the LED Matrix with the Arduino Mega can be found here:
https://learn.adafruit.com/32x16-32x32-rgb-led-matrix/new-wiring

The Setup of the Adafruit “Music Maker” Shield with the Arduino Uno can be found here:
https://learn.adafruit.com/adafruit-music-maker-shield-vs1053-mp3-wav-wave-ogg-vorbis-player/assembly

The Arduino Mega is also connected to two simple pushbuttons on a small breadboard. The first is the main button that stops the blocks in the game. This button is given 5V power from the Arduino on one side, and the other is connected to pin 52 as well as grounded through a 10kOhm resistor. The other button is the reset button, for after the game is completed. This button is connected to ground on one side, and to both the Arduino Uno and Mega reset pins on the other. (NOTE: if one of the Arduinos is off, it will cause the other one to continuously reset. If you only want one on at a time, the wire must be removed from the reset pin)

The two Arduinos are connected by their grounds, as well as two other wires. Pin 50 on the Mega should be connected to pin 8 on the Uno, and pin 51 on the Mega should be connected to pin 9 on the Uno. These wires tell the Uno when to play certain sound effects. If both are low, the Uno plays the theme. If the first is high, it plays the block stopping sound. If the second is high, it plays the game over sound. The Arduinos also need to be connected by their grounds.
