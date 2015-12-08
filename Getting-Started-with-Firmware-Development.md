Here's some quick info for people with prototype boards who want to get started with firmware development.

Hardware designs are in this (greatfet) repo, but there is no firmware here.  Initial firmware used for board bring-up is a temporary hack of the HackRF firmware.  This is in the [azalea branch](https://github.com/mossmann/hackrf/tree/azalea).  Check the diff to see what changed in that branch.

There are two things working so far:

1. hackrf_usb was used in RAM (loaded by DFU) in order to test the USB interface and to use the hackrf_spiflash utility to write firmware to flash.

2. blinky was modified to exercise all four LEDs and was installed in the flash.

You will need to be familiar with the [firmware recovery procedure](https://github.com/mossmann/hackrf/wiki/Updating-Firmware#recovering-the-spi-flash-firmware) in order to use this method of installing to SPI flash.  There are other pages on the [HackRF wiki](https://github.com/mossmann/hackrf/wiki) that could be helpful to you, especially [Firmware Development Setup](https://github.com/mossmann/hackrf/wiki/Firmware-Development-Setup).

**important:** The HackRF firmware is useful for initial bring-up and hardware testing, but it is only a temporary solution.  It is not what I want to use as a framework for GreatFET firmware going forward.  Instead, I propose using NuttX as the basis for GreatFET firmware.  We will need to test the NuttX USB stack and compare its performance to the HackRF USB stack.  If the HackRF USB stack performs better, I would like to port it to NuttX or use it to figure out how the NuttX stack can be improved.

## NuttX

Dominic has started work on NuttX support for the hardware:
[https://bitbucket.org/dominicgs/nuttx_boards](https://bitbucket.org/dominicgs/nuttx_boards)

This is how I got his code to compile:

    mkdir NuttX
    cd NuttX
    git clone https://bitbucket.org/patacongo/nuttx.git nuttx
    git clone https://bitbucket.org/nuttx/apps.git apps
    git clone https://bitbucket.org/nuttx/tools.git tools
    cd nuttx
    git submodule init
    git submodule update
    cd configs
    git remote set-url origin https://bitbucket.org/dominicgs/nuttx_boards.git
        (this probably isn't the best way to do this, but it worked for me)
    git checkout master
    git pull
    cd ../tools
    ./configure.sh greatfet/nsh
    cd ../../tools/kconfig-frontends
    ./configure --enable-mconf
    make
    sudo make install
    cd ../../nuttx
    make menuconfig
        (shouldn't need to change anything but can look around and must exit)
    make
    configs/greatfet/scripts/dfu.sh 