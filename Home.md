# ShiftedLCD Library for Arduino 

Allows communication via Shift registers with alphanumerical liquid crystal displays (LCDs). 
This library works with LCD displays that are modified to use 595 Shift Register (in this case 74HC595) pin compatible. 
You can easily add Shift Register to your LCD. Please refer below link for pinouts and modifing your LCD.

This version of the library is modified thatfor to be able to add LCD support to an existing arduino project,
even if there are only a few pin (and resources) left. You can freely define all the Arduino pins for wireing,
and use other pins than D13, and D11, witch was predefined for clock and data pin.

This librarly basicly "compatible" with the original fork in 1 LCD envirolment if no special SPI library supported feature is in use.

This is SPI only library, parallel and other buses (I2C or 1Wire, etc) are not supported.


## [Install](https://github.com/kovge/ShiftedLCD/wiki/Install)

## [Hook Up](https://github.com/kovge/ShiftedLCD/wiki/Hook-Up)

