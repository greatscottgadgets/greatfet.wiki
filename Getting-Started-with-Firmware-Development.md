Here's some quick info for people with prototype boards who want to get started with firmware development.

Hardware designs are in this (greatfet) repo, but there is no firmware here.  The current host code and experimental firmware is being developed in the [GreatFET experimental](https://github.com/dominicgs/GreatFET-experimental) repository.  This is based on a subset of the HackRF firmware and Python host code.

To get started, you will need to install the dependencies:
```
sudo apt-get install gcc-arm-none-eabi libnewlib-arm-none-eabi cmake make
```

Acquire the code by cloning the repository:
```
git clone --recursive https://github.com/dominicgs/GreatFET-experimental
```

Then install the host tools:
```
cd GreatFET-experimental/host
python setupy.py build
sudo python setup.py install
```

Next build the firmware:
```
cd ../../firmware/libopencm3
make
cd ../greatfet_usb
mkdir build
cd build
cmake ..
make
```
This will produce a file named `greatfet_usb.bin` which can be written to an Azalea board using `greatfet_spiflash -w greatfet_usb.bin`

If you need to recover for an incomplete flash or a non-functional firmware, you will need to build firmware for DFU.  Return to the `firmware/greatfet_usb/build` directory and run:
```
rm -rf *
cmake -DRUN_FROM=RAM ..
make
```
This will produce a file named `greatfet_usb.dfu` which can be written to Azalea using DFU mode.  First hold the DFU button while resetting the board, `lsusb` will show a line such as `Bus 002 Device 007: ID 1fc9:000c NXP Semiconductors`, which is the NXP LPC4330 in DFU mode.  You can write the firmware to Azalea's RAM using `dfu-util --device 1fc9:000c --alt 0 --download greatfet_usb.dfu`.  The firmware will run immediately.  IF you wish to run from ROM you then need to rebuild as above and write the firmware using `greatfet_spiflash`

**Important:** This firmware is still experimental and under a GPL2 license.  In the future we wish to move to a BSD or Apache 2.0 license model and will likely migrate to an RTOS such as [Zephyr](https://www.zephyrproject.org/) or [MyNewt](https://mynewt.apache.org/)
