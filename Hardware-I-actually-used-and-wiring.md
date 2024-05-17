Originally, I wanted to use two LED matrix displays to display home and away score. This was not possible using only one microcontroller. The reason is that the MAX 7219 drivers for the matrix displays need a serial clock. There is only one clock pin built into the Arduino, so I made a decision to do all display capabilities on an Adafruit 2050 TFTLCD. This gave me color capabilities and the ability to simplify my software. 

![IMG_2701](https://github.com/jbowens130/pinball-scoring/assets/158515070/9da90167-a4ab-4acc-a075-05b4f28569e8)

*****************TO USE THIS SCREEN IN SPI MODE, YOU NEED TO SOLDER THE IM2 JUMPER ON THE BACK OF THE BOARD CLOSED OR JUMP THE IM2 PIN TO THE 3Vo PIN ON THE SCREEN. DO NOT ACCIDENTALLY TIE THE IM2 PIN TO 5 VOLTS*******************************
**Check the read me for the location of this jumper**

This was done with an Arduino Uno, for other boards go check out Adafruit's tutorial: https://learn.adafruit.com/adafruit-3-5-color-320x480-tft-touchscreen-breakout/spi-wiring-and-test
Pin Assignments are as follows (I don't have fritzing): 

* Vin to Arduino 5v
* GND to Ground
* CLK to Arduino 13
* MISO to Arduino 12
* MOSI to Arduino 11
* CS to Arduino 10
* C/D to Arduino 9
* RST to Arduino 8

You can change CS, CD and RST if you want. These are just digital pins driving high and low. 
This picture shows the correct pin headers for SPI communication.
![IMG_2727](https://github.com/jbowens130/pinball-scoring/assets/158515070/f36eaec6-cff9-48d3-ad90-2ee1cffc9a01)


For mounting, I just cut a section out of the cardboard with a hobby knife, it gave a snug fit. 
![IMG_2699](https://github.com/jbowens130/pinball-scoring/assets/158515070/ba8037e2-9369-427f-b527-3381302f30b3)


For communication, you will need four wires. 
* Pin 2 on display Arduino goes to pin 2 on playfield Arduino
* Pin 3 on display Arduino goes to pin 3 on playfield Arduino
* Pin 4 on display Arduino goes to pin 4 on playfield Arduino
* **Last wire is a common ground, for this communication to work you must ground the Arduinos together. Run a wire from the ground on one Arduino to the ground on the other**

The final product will look like this: 

https://github.com/jbowens130/pinball-scoring/assets/158515070/e5490fee-e4d0-4b6f-9057-2b8cf372da0d

