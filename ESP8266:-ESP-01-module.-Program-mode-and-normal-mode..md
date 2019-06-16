To program the module, pick up an ftdi uart to serial and:

`FTDI---------------ESP-01`

GND----------------GND

3,3V---------------VCC

RX-----------------TX

TX-----------------RX

3,3V---------------CH_PD

GND----------------GPIO_0

After programming, just disconnect GPIO_0 from ground and connect module's reset pin to 3,3V. Done!

Here is a VERY accurate representation of the pins on the module:

![](https://github.com/arodrigoca/myNotes/blob/master/esp-01-pinout.png)
