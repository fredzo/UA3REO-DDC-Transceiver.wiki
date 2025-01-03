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
For that reason, it's recommended to calibrate your transceiver on higher frequencies, where frequency multiplier is higher, and where compensation modification will have greater effect.

For calibration, you will need a reference