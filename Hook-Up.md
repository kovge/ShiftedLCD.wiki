# How to hook it up?

Thanks for 42bots.com we have the following diagram to hook it up:

![hook up](http://42bots.com/wp-content/uploads/2013/12/arduino-lcd-liquidcrystal-spi-connections-v3.png)

## Used Components:
 * 10K Potentiometer
 * 470 Ohm Resistor
 * 74HC595 Shift register. see pinout here [74hc595 pinouts](https://learn.adafruit.com/74hc595/pinouts)
 * Jumper cables
 * 1602 LCD Module. HD44780 compatible LCD Module, pinout: [LCD Pinout](https://i.stack.imgur.com/stbEF.png)
 * Your favorite Arduino 

## Example Hookup Between Arduino and 74HC595: 
 * `GND` -> `8` 74HC595 
 * `5V` -> `10` 74HC595 
 * Arduino `D13` -> `11` clock pin/SH_CP of 74HC595  (You can chosse other Arduino pin if you need)
 * Arduino `D9` -> `12` latch pin/ST_CP of 74HC595   (You can chosse other Arduino pin if you need)
 * `GND` -> `13` 74HC595 
 * Arduino `D11` -> `14` data pin/DS of 74HC595   (You can chosse other Arduino pin if you need)
 * `5V` -> `16` 74HC595 
 

## Hookup between 74HC595 and LCD Display:

 * 74HC595 (QB) `1` -> `RS` LCD
 * `GND` -> `RW` LCD ( we set it LOW, we just want to send data to lcd)
 * 74HC595 (QD) `3` -> `E` LCD (enable)
 * 74HC595 (QE) `4` -> `D4` LCD (data)
 * 74HC595 (QF) `5` -> `D5` LCD (data)
 * 74HC595 (QG) `6` -> `D6` LCD (data)
 * 74HC595 (QH) `7` -> `D7` LCD (data)

## Hookup LCD Display to Potmeter and Power supply:

***

 * `GND` -> `K` LCD (Kathode , background light)
 * `5V` -> `Resistor` -> `A` LCD (Anode , background light)

***

 * Potmeter `Middle` -> `V0` LCD (contrast)
 * `GND` -> `downer side pin` of potmeter
 * `5V` -> `upper side pin` of potmeter

***

 * `GND` -> `GND` LCD 
 * `5V` -> `VCC` LCD 

## Alternative Hookup between an upside down flipped 74HC595 and LCD Display:

 * 74HC595 (QH) `7` -> `RS` LCD
 * `GND` -> `RW` LCD ( we set it LOW, we just want to send data to lcd)
 * 74HC595 (QF) `5` -> `E` LCD (enable)
 * 74HC595 (QE) `4` -> `D4` LCD (data)
 * 74HC595 (QD) `3` -> `D5` LCD (data)
 * 74HC595 (QC) `2` -> `D6` LCD (data)
 * 74HC595 (QB) `1` -> `D7` LCD (data)
 