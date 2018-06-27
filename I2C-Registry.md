The following I2C addresses (in 8-bit format) are reserved by certain neighbors:

address   | neighbor
----------|---------
0x00      | reserved, general call
0x01      | reserved, start byte
0x02-0x03 | reserved, CBUS
0x04-0x05 | reserved, different bus formats
0x06-0x07 | reserved, future purposes
0x08-0x0F | reserved, high speed master code
0x20-0x21 | Operacake (HackRF add-on in optional neighbor mode)
0x40-0x41 | [Crocus](Crocus)
0x4C-0x4F | [Narcissus](Narcissus)
0xF0-0xF7 | reserved, 10-bit slave addressing
0xFA-0xFF | reserved, future purposes