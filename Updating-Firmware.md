# Updating Firmware
In the journey of getting started with your Wolf Transceiver, the first thing you might want to do is update the firmware.

The Wolf firmware is separated in 2 files:
* STM32: the software run by the main processor of the Wolf,
* FPGA: the program for the [Field-programmable gate array](https://en.wikipedia.org/wiki/Field-programmable_gate_array) used by the Wolf.

To update the STM32 firmware, you need to enter DFU mode. This can be done with `Menu/DFU Mode/Run` or by forcing DFU mode if you wolf fails to boot ([[see procedure bellow|Updating-Firmware#force-DFU-mode]]).

FPGA program update is made using your Wolf's File Manager ([[see bellow|Updating-Firmware#fpga-software-update]]).

## Knowing the current firmware version
To check the SM32 and FPGA version currently installed in your Wolf you need to go in `Menu/System Info`:

<img src="https://github.com/user-attachments/assets/94e9e9d8-6ed3-42d8-8510-7afadef54cc5" width=50%>

## Firmware update requirements
To update the firmware, you will need:
1. A Micro SD card (32 Gb or less)
1. A PC running the latest version of [STM32CubeProgrammer software](https://www.st.com/en/development-tools/stm32cubeprog.html)
1. A _**good quality**_ USB (type C) cable
1. The firmware files

The latest firmware can be downloaded on [UA3REO Dmitry's DropBox](https://www.dropbox.com/sh/jrs38c2iwtxk6c1/AACUw9yrOuv3P8LjwSxlcpqIa?dl=0).

STM32 file can be found in `STM32/<version>` folder. In this folder you need the one `.bin` file that matches your hardware.

For example if you have a 7 inch Wolf with a RA8875/GT911 screen (like the Zastone ZT7500) you need to download the `WOLF-RA8875_GT911.bin` file.

The FPGA file is updated less frequently. At the time of writing this page, the latest FPGA version is 10.0.0.
It can be downloaded in the `FPGA/Wolf/<version>` folder, file named `WOLF.jic`.

## Recommendations
Once you have checked you current FPGA and STM32 version you will know if you need to update both or only the STM32 firmware.

If you need to update both, always start with the STM32 file.

Before updating the firmware, make sure backup your settings and calibration data on a SD card as explained in the [[Import/Export Settings page|Import-Export-Settings-and-Calibration]].

The firmware update procedure required to keep the power button of your Wolf pressed for the whole time, while your are interacting with the STM32CubeProgrammer software. Make sure to be comfortably installed to that you can operate your PC with one and, and keep the power button pressed with the other.

If you release the power button before the end of the procedure, you will brick your Wolf and have to open it to force it in DFU mode (see procedure bellow).

Take the time to watch the full demonstration video and understand it before your start the update procedure.

At the end of the upload procedure on the STM32CubeProgrammer software make sure to click to "Disconnect" **_before_** you release the powder button of your Wolf.

## Firmware update procedure
Here is a demonstration of the firmware update procedure:
[![Firmware update procedure](http://img.youtube.com/vi/ZPKriEr_4VA/0.jpg)](http://www.youtube.com/watch?v=ZPKriEr_4VA "Firmware update procedure")

And here is [[a PDF firmware update procedure written by Pete Pete WK8S|https://raw.githubusercontent.com/fredzo/UA3REO-DDC-Transceiver/db8fa0b5737e725b4669c6e7906d8f07c4dcf113/Stuff/Manuals/Wolf%20STM32%20Firmware%20loading%20PDF.pdf]].

### STM32 firmware upload
To upload a new version of the STM32 firmware:
1. Backup you Settings and Calibration as explained in the [[Import/Export Settings page|Import-Export-Settings-and-Calibration]]
1. Launch the STM32CubeProgrammer software 
1. Open the firmware `.bin` file
1. Set the connection mode to USB in the STM32CubeProgrammer software
1. Connect your PC and the Wolf via the USB cable
1. On your Wolf go to `Menu/DFU Mode/Run`
1. Your Wolf will turn Off, press and hold the power button, **_DON'T RELEASE THE POWER BUTTON UNTIL THE END OF THE PROCEDURE_**
1. On the STM32CubeProgrammer software  click on the Download button and wait for the procedure to complete, this should take a few secconds
1. At the end you will get a confirmation message, click OK
1. Click `Disconnect` on the STM32CubeProgrammer software
1. You can now release the power button on you Wolf, it will restart and load the default configuration and calibration
1. Restore your Settings and Calibration as explained in the [[Import/Export Settings page|Import-Export-Settings-and-Calibration]]

### FPGA software update
1. Copy you FPGA `.jic` file to a SD card
1. Insert the SD card in your Wolf and power it on
1. Go to `Menu/SD Card/File Manager`
1. Browse to your `.jic` and select it using the FUNC 2 Knob/Button
1. When prompted select `Flash FPGA Software`

## Force DFU mode
If something goes wrong during STM32 firmware update procedure, your Wolf might no longer be able to boot.

If this happens, don't panic, there is a way to force it entering DFU mode and uploading the firmware again.

To do so, you will need to open your Wolf and short the "BOOT 0" header on the main board:
![wolf-dfu-mode](https://github.com/user-attachments/assets/f2080b19-d78c-4fee-ae66-ff1e2e78ac14)