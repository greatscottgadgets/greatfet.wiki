Quince is a GreatFET neighbor that serves as a Software Defined Radio (SDR) receiver for the 2.4 GHz band using a 1-bit sampling technique.  It is intended specifically to enable all-channel Bluetooth monitoring, but it should support additional uses.

The first revision of Quince consists only of a TLV3502 dual comparator and connectors.  In addition to connecting to an [Azalea](Azalea), it plugs into the baseband header of HackRF One.  This permits experimentation with a 1-bit ADC in conjunction with HackRF One's RF section.  The comparators convert the HackRF's differential analog baseband signals into logic-level signals that are sampled by Azalea's SGPIO peripheral.

Lower cost comparators that may have sufficient bandwidth:
* TLV3202, comparator, $0.60
* NCS2250, single, $0.20

In the future we'll give Quince its own RF section, likely based on the AD8347 quadrature demodulator.  This will require synthesis of a 2.4 GHz Local Oscillator (LO).  Our leading candidate frequency synthesizer is ADF4360-0.

It might be more cost-effective to use a wireless transmitter or transceiver IC to generate the LO, such as:
* CC2500
* ADF7242 (consider combining with [Lucky Bamboo](Lucky-Bamboo))

As an alternative to the comparators (and possibly to the quadrature demodulator as well) we may investigate the use of LVDS input on an FPGA.