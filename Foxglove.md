Foxglove is the code name for a level shifting neighbor.  It should be useful
for interfacing with external targets at variety of I/O voltage levels using a
wide variety of protocols including SPI, I2C, UART, and JTAG.  It should also
be useful for logic analysis and automated probing of interfaces.

## Level Shifting

Our level shifting solution is likely to be the Silego GreenPAK.  We have also
considered the NXP 74LVCH1T45GW,125 level shifter (one on each pin).

## Pin Multiplexing

It should be possible to switch arbitrary external wires to a variety of pins
on the microcontroller (J1 and J2) in order to support a wide range of
microcontroller peripherals.  We'll likely use an iCE40 FPGA or a CPLD for this
multiplexing function, but this function may be moved to a separate neighbor
that could optionally be used in conjunction with Foxglove.
