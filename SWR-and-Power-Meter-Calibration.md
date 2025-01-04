# SWR and Power Meter Calibration

Your Wolf is equipped with an integrated SWR and Power Meter.

Before you go on air with your Wolf it is **very important** to **calibrate its SWR Meter** so that it can properly protect itself from high SWR operation and precisely set the internal tuner.

In this page we will see how to perform SWR and Power Meter calibration both at the same time.

## Reference equipment

To calibrate your Wolf's SWR and Power meter we will obviously need a trusted SWR/Power meter for both HF and VHF bands to serve as a reference.

## Wolf SWR/Power meter calibration

The SWR/Power Meter of the Wolf can be adjusted per band in the `Menu\Calibration\RX` menu (check [[here|FAQ#i-cant-find-the-calibration-menu-where-is-it-]] if you can't find the `Calibration` menu):

![image](https://github.com/user-attachments/assets/166d15f3-b2b2-4c40-88ab-e934b4370108)

![image](https://github.com/user-attachments/assets/ce77efe9-70be-4788-a7db-8ef1294d3fd2)

Here are the available bands:
* `S METER LHF`: 160m / 80m,
* `S METER MHF`: 40m / 30m / 20m / 17m,
* `S METER HHF`: 15m / 12m / 10m,
* `S METER 6M`: 6m,
* `S METER 2M`: 2m.

For each band:
* use `SWR FWD RATE` to calibrate the Power meter,
* and `SWR BWD RATE` to calibrate the SWR meter.

You will have to calibrate the SWR/Power meter for all the bands that you are using.

## Calibration procedure
To calibrate the SWR/Power meter of each band we will:
1. Connect the output of the Wolf to the TX input of the reference SWR meter,
1. Connect the antenna to the ANT output of the reference SWR meter,
1. Find a frequency where your antenna as a SWR value around 1.5 (set the Wolf power to 10% to search for that frequency without damaging the PA),
1. Set the Wolf power to 100% and press the PTT button,
1. Set the Wolf mode to `NFM`,
1. Adjust the `SWR FWD RATE` (for Power) and `SWR BWD RATE` (for SWR) values so that the Power and SWR values displayed on the Wolf match the ones from the reference SWR meter.

Here are some examples:

* LHF band:

![image](https://github.com/user-attachments/assets/c27730fe-d3da-41d5-b195-8bb744c55860)

![image](https://github.com/user-attachments/assets/368085d9-5fb7-4ee1-9912-eb9ba3c9453d)

* MHF band:

![image](https://github.com/user-attachments/assets/2019e2dd-7969-4a99-bfa4-b695fe77543a)

![image](https://github.com/user-attachments/assets/f0c71bc8-5674-4fd3-afe9-dff0f13ea496)

* HHF band:

![image](https://github.com/user-attachments/assets/ca941c9b-fc88-4ef0-8263-27388f5d9fe2)

![image](https://github.com/user-attachments/assets/6459a32a-3939-4e30-96a8-c13eb9e38515)

* 2m band:

![image](https://github.com/user-attachments/assets/fbf893be-22f6-4bd3-b867-b95e89718e8e)

![image](https://github.com/user-attachments/assets/5b24183f-813b-499f-80b2-0fcf6b740dc3)




