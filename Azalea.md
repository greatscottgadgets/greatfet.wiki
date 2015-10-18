Azalea is the code name for the first LPC43xx-based GreatFET board.  It will probably be renamed "GreatFET One" or something like that when/if it goes into production.  Azalea is a universal USB peripheral.  By adding expansion boards called "neighbors", you can turn GreatFET Azalea into a USB peripheral that does almost anything.  Most importantly it is designed to be a successor to the [GoodFET](http://goodfet.sourceforge.net/) project, providing the functions of not just one GoodFET board but of several popular variants.

Features:
* LPC4330 microcontroller (U1)
* Hi-Speed USB port (USB0) for connection to a host computer
* Expansion interface (J1 and J2) of 80 pins (2 female headers with 2 rows of 20 pins)
* Bonus row of 20 male pins (J7)
* 4 indicator LEDs
* 2 buttons, primarily for development (DFU and RESET, just like HackRF One)
* Full Speed USB port (USB1) for connection to a target (like [Facedancer](http://travisgoodspeed.blogspot.com/2012/07/emulating-usb-devices-with-python.html))
* Power switching for use of USB1 as either host or device
* Real Time Clock with crystal
* 3.3 V regulator that can supply some power to neighbors
* 2 MB flash memory
* Unpopulated Cortex Debug Header (J5) for JTAG or SWD

GreatFET is designed to provide a significant step up in capabilities from GoodFET while making the design manufacturable at a lower cost than GoodFET.  In addition to being designed for automated assembly, it can be hand-assembled with a soldering iron, though it is a more complicated assembly than GoodFET.  An important similarity to GoodFET is that GreatFET has a USB bootloader in ROM, so it is possible to build a board by hand and install firmware onto it without the need of any external programming hardware.

## J5 (JTAG) Pinout

|Pin|Symbol    |Notes          |U1 Pin|
|---|----------|---------------|------|
|1  |VCC|3.3 V |               |      |
|2  |TMS/SWDIO |               |30    |
|3  |GND       |               |      |
|4  |TCK/SWDCLK|pull-up        |27    |
|5  |GND       |               |      |
|6  |TDO/SWO   |pull-up        |31    |
|7  |          |not connected  |      |
|8  |TDI       |               |26    |
|9  |GND       |               |      |
|10 |RESET#    |pull-up, button|128   |
