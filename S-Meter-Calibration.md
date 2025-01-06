# S Meter Calibration

Once you have [[calibrated the frequency|Frequency-Calibration]] and [[SWR and Power Meter|SWR and Power Meter Calibration]] of your Wolf, you might want to adjust the S Meter so that the displayed signal level reflects the actual signal strength.

## About S Meter
According to [[Wikipedia|https://en.wikipedia.org/wiki/S_meter]], an S meter (signal strength meter) is an indicator often provided on [communications receivers](https://en.wikipedia.org/wiki/Communications_receiver), such as [amateur radio](https://en.wikipedia.org/wiki/Amateur_radio) or [shortwave](https://en.wikipedia.org/wiki/Shortwave) broadcast receivers. The scale markings are derived from a system of reporting signal strength from S1 to S9 as part of the [R-S-T system](https://en.wikipedia.org/wiki/R-S-T_system). The term S unit refers to the amount of signal strength required to move an S meter indication from one marking to the next.

![image](https://github.com/user-attachments/assets/e6f4065d-c8fc-4938-a9ff-33a239f0e2a9)

S Meter values correspond to the signal RMS amplitude in a 50 Ohm load expressed in micro-volts or dBm.

There are two different scales, one for HF and another for VHF/UHF:

![image](https://github.com/user-attachments/assets/234f44c2-00d9-4459-b228-8cd4d749a490)

## Reference signal with [[Tiny SA|https://www.tinysa.org/wiki/]]
To calibrate a S Meter we need a reference signal. [[Tiny SA|https://www.tinysa.org/wiki/]] is a perfect tool for that with it's [[signal generator feature|https://tinysa.org/wiki/pmwiki.php?n=TinySA4.SignalGenerator]].

Using the `Low Output` of the Tiny SA or Tiny SA Ultra, we can generate a sine wave of the desired frequency and set it's amplitude directly in dBm:

![image](https://github.com/user-attachments/assets/312892ef-1c31-42a9-b838-3300237fd1aa)

## Wolf S Meter calibration
The S Meter of the Wolf can be adjusted per band in the `Menu\Calibration\RX` menu (check [[here|FAQ#i-cant-find-the-calibration-menu-where-is-it-]] if you can't find the `Calibration` menu):

![image](https://github.com/user-attachments/assets/940220bc-c559-4c4e-8e1c-9160e2c1e995)

Here are the available bands:
* `S METER LHF`: 160m / 80m,
* `S METER MHF`: 40m / 30m / 20m / 17m,
* `S METER HHF`: 15m / 12m / 10m,
* `S METER 6M`: 6m,
* `S METER 2M`: 2m,
* `S METER 1.25M`: 1.25m,
* `S METER 70CM`: 70cm,
* `S METER 23CM`: 23cm,
* `S METER 6CM`: 6cm,
* `S METER 3CM`: 3cm,
* `S METER 1_2CM`: 1.2cm.

You will have to calibrate the S Meter for all the bands that you are using.

## Calibration procedure
To calibrate the S Meter of each band we will:
1. Feed the `Low Output` if the Tiny SA to the appropriate antenna input of the Wolf,
1. Set the Tiny SA in Signal Generator mode,
1. Set the Tiny SA frequency in the middle of the band we want to calibrate,
1. Set the Tiny SA level to -53 dBm,
1. Set the Tiny SA `Low Output` to `ON`,
1. Set the Wolf frequency to the same value and the **mode to AM** (for all bands),
1. Disable LNA on the Wolf (`PRE` button off)
1. Adjust the `S METER` value for the band to calibrate in the calibration menu so that the S value is **S9+20dB for HF** or **S9+40dB for VHF**.

Here are some examples:

* LHF band:

![image](https://github.com/user-attachments/assets/44b01c11-98a6-443a-afa5-d56c1644fe47)

![image](https://github.com/user-attachments/assets/cf6c2063-d42c-4fcb-b550-4d647db7c65e)

* HHF band:

![image](https://github.com/user-attachments/assets/6cd3f690-1e62-4f52-9178-9c164b605569)

![image](https://github.com/user-attachments/assets/f7d0dabf-f035-4db8-92de-ebb97d48b071)


* 2m band:

![image](https://github.com/user-attachments/assets/40bc396d-34e2-4555-96da-18affac55a1e)

![image](https://github.com/user-attachments/assets/71182b2a-282a-4598-9539-02bd22a90dda)









