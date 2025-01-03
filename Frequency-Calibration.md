# Frequency Calibration
The first thing you want to calibrate on your Wolf is Frequency since you will have a hard time calibrating anything else if you can't tune your receiver to the right place.

Frequency calibration is done by adjusting the `VCXO Correction` value so that your Wolf's frequency is aligned with the rest of the world.

## Keep it warm
Your Wolf uses a 12.888 Mhz TCXO based on a CTS 581 chip.

Even though `TC` stands for `Temperature Compensated` your Wolf's frequency might slightly change when warming up.

For that reason, it is recommended to let your Wolf warm up until the Mother-Board temperature displayed on the screen is stable:

![image](https://github.com/user-attachments/assets/0d8350f3-0146-4f9c-b98e-1fe34c2ea351)

## Calibration frequency
The same TCXO frequency is used as a reference for all bands. 

For that reason, it's recommended to calibrate your transceiver on higher frequencies, where the frequency multiplier is higher, and where compensation modification will have greater effect.

We can for example use the 2m band and work at 145 Mhz.

For calibration, we will need a reference, so we'll use a trusted transceiver to transmit on 145 Mhz and check the signal on the Wolf.

## Calibration procedure
It's now time to adjust your Wolf's `VCXO Correction`!

The parameter `VCXO Correction` can be fond in `Menu/Calibration/Hardware/(page 3)/VCXO Correction` (check [[here|FAQ#i-cant-find-the-calibration-menu-where-is-it-]] if you can't find the `Calibration` menu):

![image](https://github.com/user-attachments/assets/52e48326-ae4b-4958-b8cd-afbc80bf5de4)

First set your Wolf to listen the 145 Mhz frequency and use the `FFT-` button of your bottom menu bar (by default it should be on the 3rd page) to zoom in your waterfall display to the max.





