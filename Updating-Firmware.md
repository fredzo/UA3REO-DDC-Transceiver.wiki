# Updating Firmware
In the journey of getting started with your Wolf Transceiver, the first thing you might want to do is update the firmware.

The Wolf firmware is separated in 2 files:
* STM32: the software run by the main processor of the Wolf
* FPGA: the program for the [Field-programmable gate array](https://en.wikipedia.org/wiki/Field-programmable_gate_array) used by the Wolf

## Knowing the current firmware version
To check the SM32 and FPGA version currently installed in your Wolf you need to go in `Menu/System Info`:

![wolf-sys-info](https://github.com/user-attachments/assets/94e9e9d8-6ed3-42d8-8510-7afadef54cc5 = 250x)

## Requirements
To update the firmware, you will need:
1. A Micro SD card (32 Gb or less)
2. The latest version of [STM32CubeProgrammer software](https://www.st.com/en/development-tools/stm32cubeprog.html)
3. A USB (type C) cable
4. The firmware files

The latest firmware can be downloaded on [UA3REO Dmitry's DropBox](https://www.dropbox.com/sh/jrs38c2iwtxk6c1/AACUw9yrOuv3P8LjwSxlcpqIa?dl=0).

STM32 file can be found in `STM32/<version>` folder. In this folder you need the one `.bin` file that matches your hardware.

For example if you have a 7 inch Wolf with a RA8875/GT911 screen (like the Zastone ZT7500) you need to download the `WOLF-RA8875_GT911.bin` file.

The FPGA file is updated less frequently. At the time of writing this page, the latest FPGA version is 10.0.0.
It can be downloaded 