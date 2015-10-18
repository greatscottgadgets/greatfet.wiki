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

Pin|Symbol    |Notes          |U1 Pin
---|----------|---------------|------
1  |VCC       |3.3 V          |      
2  |TMS/SWDIO |               |30    
3  |GND       |               |      
4  |TCK/SWDCLK|pull-up        |27    
5  |GND       |               |      
6  |TDO/SWO   |pull-up        |31    
7  |          |not connected  |      
8  |TDI       |               |26    
9  |GND       |               |      
10 |RESET#    |pull-up, button|128   

## J1 (NEIGHBOR1) Pinout

Pin|Symbol|Special Function|Notes    |U1 Pin|GPIO |U0 |U1 |U2  |EMC        |SGPIO|ENET      |CAN1|SSP0|SSP1|I2S0           |I2S1  |USB0     |USB1     |SD   |MISC   |PWM  |TIMER  |SCT     
---|------|----------------|---------|------|-----|---|---|----|-----------|-----|----------|----|----|----|---------------|------|---------|---------|-----|-------|-----|-------|--------
1  |GND   |                |         |      |     |   |   |    |           |     |          |    |    |    |               |      |         |         |     |       |     |       |        
2  |VCC   |                |3.3 V    |      |     |   |   |    |           |     |          |    |    |    |               |      |         |         |     |       |     |       |        
3  |P4_9  |                |         |33    |5[13]|   |   |    |           |14   |          |RD  |    |    |               |      |         |         |     |       |     |       |CTIN_6  
4  |P0_0  |                |         |32    |0[0] |   |   |    |           |0    |RXD1      |    |    |MISO|TX_WS          |TX_WS |         |         |     |       |     |       |        
5  |P4_10 |                |         |35    |5[14]|   |   |    |           |15   |          |    |    |    |               |      |         |         |     |       |     |       |CTIN_2  
6  |P0_1  |                |         |34    |0[1] |   |   |    |           |1    |TX_EN     |    |    |MOSI|               |TX_SDA|         |         |     |       |     |       |        
7  |P1_0  |                |         |38    |0[4] |   |   |    |A5         |7    |          |    |SSEL|    |               |      |         |         |     |       |     |       |CTIN_3  
8  |P5_0  |                |         |37    |2[9] |   |DSR|    |D12        |     |          |    |    |    |               |      |         |         |     |       |MCOB2|T1_CAP0|        
9  |P5_1  |                |         |39    |2[10]|   |DTR|    |D13        |     |          |    |    |    |               |      |         |         |     |       |MCI2 |T1_CAP1|        
10 |P1_1  |boot selection  |pull-up  |42    |0[8] |   |   |    |A6         |8    |          |    |MISO|    |               |      |         |         |     |       |     |       |CTOUT_7 
11 |CLK0  |                |         |45    |     |   |   |    |CLK0, CLK01|     |REF_CLK   |    |    |SCK |               |      |         |         |CLK  |CLKOUT |     |       |        
12 |P1_2  |boot selection  |pull-down|43    |0[9] |   |   |    |A7         |9    |          |    |MOSI|    |               |      |         |         |     |       |     |       |CTOUT_6 
13 |P1_5  |                |         |48    |1[8] |   |   |    |CS0#       |15   |          |    |    |SSEL|               |      |PWR_FAULT|         |POW  |       |     |       |CTOUT_10
14 |P5_2  |                |         |46    |2[11]|   |RTS|    |D14        |     |          |    |    |    |               |      |         |         |     |       |MCI1 |T1_CAP2|        
15 |P1_7  |                |         |50    |1[0] |   |DSR|    |D0         |     |          |    |    |    |               |      |PPWR     |         |     |       |     |       |CTIN_1  
16 |P1_6  |                |         |49    |1[9] |   |   |    |WE#        |14   |          |    |    |    |               |      |         |         |CMD  |       |     |       |CTIN_5  
17 |P1_9  |                |         |52    |1[2] |   |RTS|    |D2         |     |          |    |    |    |               |      |         |         |DAT0 |       |     |       |CTOUT_11
18 |P1_8  |                |         |51    |1[1] |   |DTR|    |D1         |     |          |    |    |    |               |      |         |         |VOLT0|       |     |       |CTOUT_12
19 |P5_3  |                |         |54    |2[12]|   |RI |    |D15        |     |          |    |    |    |               |      |         |         |     |       |MCI0 |T1_CAP3|        
20 |P1_10 |                |         |53    |1[3] |   |RI |    |D3         |     |          |    |    |    |               |      |         |         |DAT1 |       |     |       |CTOUT_14
21 |P1_12 |                |         |56    |1[5] |   |DCD|    |D5         |8    |          |    |    |    |               |      |         |         |DAT3 |       |     |T0_CAP1|        
22 |P1_11 |                |         |55    |1[4] |   |CTS|    |D4         |     |          |    |    |    |               |      |         |         |DAT2 |       |     |       |CTOUT_15
23 |P5_5  |                |         |58    |2[14]|   |DCD|    |D9         |     |          |    |    |    |               |      |         |         |     |       |MCOA1|T1_MAT1|        
24 |P5_4  |                |         |57    |2[13]|   |CTS|    |D8         |     |          |    |    |    |               |      |         |         |     |       |MCOB0|T1_MAT0|        
25 |P1_14 |                |         |61    |1[7] |   |RXD|    |D7         |10   |          |    |    |    |               |      |         |         |     |       |     |T0_MAT2|        
26 |P1_13 |                |         |60    |1[6] |   |TXD|    |D6         |9    |          |    |    |    |               |      |         |         |CD   |       |     |T0_CAP0|        
27 |P5_6  |                |         |63    |2[15]|   |TXD|    |D10        |     |          |    |    |    |               |      |         |         |     |       |MCOB1|T1_MAT2|        
28 |P1_15 |                |         |62    |0[2] |   |   |TXD |           |2    |RXD0      |    |    |    |               |      |         |         |     |       |     |T0_MAT1|        
29 |P5_7  |                |         |65    |2[7] |   |RXD|    |D11        |     |          |    |    |    |               |      |         |         |     |       |     |T1_MAT3|        
31 |P1_18 |                |         |67    |0[13]|   |   |DIR |           |12   |TXD0      |RD  |    |    |               |      |         |         |     |       |     |T0_MAT3|        
32 |P1_17 |                |         |66    |0[12]|   |   |UCLK|           |11   |MDIO      |TD  |    |    |               |      |         |         |     |       |     |T0_CAP3|        
33 |P9_5  |                |         |69    |5[18]|TXD|   |    |           |3    |          |    |    |    |               |      |         |PPWR     |     |       |MCOA1|       |        
34 |P9_6  |                |         |72    |4[11]|RXD|   |    |           |8    |          |    |    |    |               |      |         |PWR_FAULT|     |       |MCOB1|       |        
35 |P2_0  |                |         |75    |5[0] |TXD|   |    |A13        |4    |MDC       |    |    |    |               |      |PPWR     |         |     |ISP_TXD|     |T3_CAP0|        
36 |P6_0  |                |         |73    |     |   |   |    |           |     |          |    |    |    |RX_MCLK, RX_SCK|      |         |         |     |       |     |       |        
37 |P1_20 |                |         |70    |0[15]|   |   |    |           |13   |TXD1      |    |    |SSEL|               |      |         |         |     |       |     |T0_CAP2|        
38 |P1_19 |                |         |68    |     |   |   |    |           |     |REF_CLK   |    |    |SCK |RX_MCLK        |TX_SCK|         |         |     |CLKOUT |     |       |        
39 |P1_4  |                |         |47    |0[11]|   |   |    |BLS0#      |11   |          |    |    |MOSI|               |      |IND0     |         |VOLT1|       |     |       |CTOUT_9 
39 |P1_16 |                |         |64    |0[3] |   |   |RXD |           |3    |CRS, RX_DV|    |    |    |               |      |         |         |     |       |MCOA2|T0_MAT0|        
40 |P1_3  |                |         |44    |0[10]|   |   |    |OE#        |10   |          |    |    |MISO|               |      |IND1     |         |     |       |     |       |CTOUT_8 
