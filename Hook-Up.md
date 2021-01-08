# How to hook it up?

Thanks for 42bots.com we have the following diagram to hook it up:

![hook up](http://42bots.com/wp-content/uploads/2013/12/arduino-lcd-liquidcrystal-spi-connections-v3.png)

## Used Components:
 * 10K Potentiometer
 * 470 Ohm Resistor
 * 74HC595 Shift register. see pinout here [https://learn.adafruit.com/74hc595/pinouts](74hc595 pinouts)
 * Jumper cables
 * 1602 LCD Module (HD44780 compatible LCD Module, pinout: [https://i.stack.imgur.com/stbEF.png](LCD Pinout)) 
 * Your favorite Arduino 

## Example Hookup Between Arduino and 74HC595: 
 * `GND` -> 74HC595 `8`
 * `5V` -> 74HC595 `10`
 * Arduino `D13` -> clock pin/SH_CP of 74HC595 `11` (You can chosse other Arduino pin if you need)
 * Arduino `D9` -> latch pin/ST_CP of 74HC595 `12`  (You can chosse other Arduino pin if you need)
 * `GND` -> 74HC595 `13`
 * Arduino `D11` -> data pin/DS of 74HC595 `14`  (You can chosse other Arduino pin if you need)
 * `5V` -> 74HC595 `16`
 

## Hookup between 74HC595 and LCD Display:
 * `GND` -> `GND` LCD 
 * `5V` -> `VCC` LCD 
 * Potmeter `Middle` -> `V0` LCD (contrast)
 * 74HC595 `1` -> `RS` LCD
 * `GND` -> `RW` LCD ( we set it LOW, we just want to send data to lcd)
 * 74HC595 `3` -> `E` LCD (enable)
 * 74HC595 `4` -> `D4` LCD (data)
 * 74HC595 `5` -> `D5` LCD (data)
 * 74HC595 `6` -> `D6` LCD (data)
 * 74HC595 `7` -> `D7` LCD (data)
 * `GND` -> `Resistor` -> `A` LCD (Anode , background light)
 * `GND` -> `K` LCD (Kathode , background light)
 