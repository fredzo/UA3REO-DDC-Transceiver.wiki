# Power Calibration
The Wolf 100W version ([[RU4PN RF board|https://allqso-ru.translate.goog/articles/?idtext=16&fbclid=IwY2xjawHPdcxleHRuA2FlbQIxMQABHc3qT34CF65uKNX3HRc9JiMF9qTGr_DZnWL17CYipXxMPdjlWmYCL88e3g_aem_NCt727mRcCXAIfQbN9_SNg&_x_tr_sl=auto&_x_tr_tl=en&_x_tr_hl=en&_x_tr_pto=wapp]]) uses [[Mitsubishi RD100HHF1 (100W HF)|https://www.mitsubishielectric.co.jp/semiconductors/hf/products/datasheet/rd100hhf1c.pdf]] and [[Mitsubishi RA80H1415M1 (60W VHF/UHF)|https://www.mitsubishielectric.co.jp/semiconductors/hf/products/datasheet/ra80h1415m1.pdf]] for PA.

To get the most power out of the PA without over-driving it, we need to find the sweet spot for the PA input signal amplitude.

## Reference equipment

To adjust the Wolf's PA input signal we will need a Power meter for both HF and VHF bands. This will help us monitoring the PA output Power while adjusting the input signal to find the sweet spot.

## Wolf Power calibration

The Wolf allows us to adjust the PA input signal per band in the `Menu\Calibration\TX` menu (check [[here|FAQ#i-cant-find-the-calibration-menu-where-is-it-]] if you can't find the `Calibration` menu):

![image](https://github.com/user-attachments/assets/096f8f30-7af7-4624-954b-4010fa39d3ed)

![image](https://github.com/user-attachments/assets/df6e4ea3-ea5f-4737-b9c4-58906185327c)

Here are the available bands:
* 2200m,
* 630m,
* 160m,
* 80m,
* 60m,
* 40m,
* 30m,
* 20m,
* 17m,
* 15m,
* 12m,
* CB,
* 10m,
* 6m,
* 4m,
* 2m,
* 1.25m,
* 70cm,
* 23cm,
* 13cm,
* 6cm,
* 3cm,
* QO100,
* 1.cm.
* `6M`: 6m,
* `2M`: 2m.

You will have to calibrate the PA input signal amplitude for all the bands that you are using.

## Calibration procedure
To calibrate the PA input signal amplitude of each band, we will:
1. Connect the output of the Wolf to the TX input of the reference Power meter,
1. Connect a dummy load to the ANT output of the reference Power meter,
1. Set a frequency in the middle of the desired band
1. Set the mode to `NFM` 
1. Set the Wolf power to 100%
1. Press and hold the PTT button
1. Adjust the `RF Gain` by increasing it until the point where the output power on the Power Meter doesn't increase any more
1. If needed, decrease the `RF Gain` again to the point where the output power starts decreasing again

### Video
Here is a [calibration demonstration video from N4GW de Mike Christiansen](http://www.youtube.com/watch?v=6aavYDElB5k).

### Examples
Here are some examples:
* 2m:

![image](https://github.com/user-attachments/assets/afca09e6-16d9-41f5-9b06-387e2b51b087)

![image](https://github.com/user-attachments/assets/43f0d966-f28d-400d-92d1-721b9ead9f9b)

* 12m:

![image](https://github.com/user-attachments/assets/9c143947-9b8f-4485-9876-9a086fd8199f)

![image](https://github.com/user-attachments/assets/bec7ee82-3bff-4427-a3ca-7c6dbeb7f598)

* 15m:

![image](https://github.com/user-attachments/assets/2c66e36a-5089-4cc3-afdc-52116269c784)

![image](https://github.com/user-attachments/assets/74db9db0-e604-40fa-9edc-0e819ec97011)

* 17m: 

![image](https://github.com/user-attachments/assets/62d3c847-d90f-476a-9e20-6b3355f56b74)


![image](https://github.com/user-attachments/assets/b7608f8f-b55f-4aae-90ea-960461027bc0)

* 20m:

![image](https://github.com/user-attachments/assets/e64c025e-265c-446e-ac78-9d1ff059e2c3)


![image](https://github.com/user-attachments/assets/90f0c5be-4f01-4cd3-b095-beb5fb21e3cd)

* 30m:

![image](https://github.com/user-attachments/assets/7b1ff77c-8060-4981-8622-e31d22525f73)

![image](https://github.com/user-attachments/assets/051992f3-d67f-4bb8-831a-4d1b9490443e)


* 40m:

![image](https://github.com/user-attachments/assets/f45b736d-653a-44f6-945b-1ae58db9dfde)

![image](https://github.com/user-attachments/assets/330e1035-15ce-4b9a-9122-d301f35cb90f)

* 80m:

![image](https://github.com/user-attachments/assets/9c1661db-e243-43c2-a801-5911fd983993)

![image](https://github.com/user-attachments/assets/eb2d797c-1c5a-4d00-b940-b2301fbd4232)

* 160m:

![image](https://github.com/user-attachments/assets/9c4fdfbe-13ff-4331-82c9-867bee990b3d)

![image](https://github.com/user-attachments/assets/791fa0a8-1874-4d25-acff-cd597c282fed)
