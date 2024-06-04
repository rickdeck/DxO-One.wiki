The DxO-ONE camera relies on a Smartphone App for communication.

By connecting the Device to an iPhone Lightning Port, downloading/opening of the DxO-ONE application is triggered, which starts authentication.


# App Developer Mode
There is a hidden Developer Mode in the Android App, which doesn't really serve much of a purpose at this moment. It could however be interesting to learn about the communication between app and Camera.

#### 1. Enter Developer Mode
  1. Start application without Camera connected
  2. On the "Please connect your DxO ONE" Screen, tap 10x in lower right corner of the screen
  3. (Developer Menu opens)  

![DxO-App_DevMode#1](https://github.com/rickdeck/DxO-One/assets/62137044/9fcd1c28-002f-4767-9d7e-00add4cedfb2)

#### 2. Quit Developer Mode
  To quit the Developer Mode, you need to disconnect the activated cameras again:
  1. Open Settings-Menu (top-left Gallery button, then select top-left hamburger icon)
  2. Select [Developer Menu]
  3. Disable enabled Camera-Simulators


#### 3. Content of Developer Mode Menu
The developer mode menu offers to connect to two different cameras and an option to instantly crash the app
![DxO-App_DevMode#2](https://github.com/rickdeck/DxO-One/assets/62137044/a12bd8d5-d307-4559-b18a-3603a14a0a74)


- **Camera Simulator:**
  Closed-loop simulator of Camera communication (the App will behave like its connected to a camera, and the simulated Camera will reply as expected with the defined latency)
- **Raspberry Pi Camera Server:**
  App will (try to) reach a Raspberry Pi on the local network which runs a (unknown DxO-proprietary) Camera Server to communicate with. Unfortunately there is no image publicly available of Raspberry Pi to respond correctly.

**Available Options:**
1. Camera Simulator
   1. Connect with Camera Simulator (On/Off)
   2. Simulator communication latency
2. Raspberry Pi Camera Server
   1. Connect with Pi Camera Server (On/Off)
   2. Host (Select Hostname to connect to) 
3. Others
   1. Crash the App!


# Known DxO-ONE Smartphone App/Firmware Versions:

Here's the list of known releases of the Smartphone App on iOS or Android Store.
(Source: AppStore/PlayStore)

## 1. iOS (com.dxo.DxO-ONE)

| Size   | App ID/Version         | Release-Date      | Contains Firmware | Comment       |
| ------ |:------------------:|:-----------------:|:-----------------:|:-------------:|
|61.63 MB|841504467 3.2.0 / 13|2021-04-16 16:50:40|DXOSYS_3.2.0.ecef5ef809.BIN|
|61.63 MB|826576977 3.2.0 / 13|2021-04-16 16:50:40|DXOSYS_3.2.0.ecef5ef809.BIN|
|59.84 MB|826049926 3.1.0 / 7|2018-02-06 02:36:12|DXOSYS_3.1.0.bd724debcc.BIN|
|59.39 MB|824330040 3.0.1 / 1|2017-10-31 01:36:10|DXOSYS_3.0.1.d03f093ec4.BIN|
|59.14 MB|823952930 3.0 / 7|2017-10-12 05:11:58|DXOSYS_3.0.0.2ca030355c.BIN|
|58.53 MB|821651626 2.2.0 / 9|2017-04-06 03:34:50|DXOSYS_2.2.0.b0134c0bb8.BIN|
|58.53 MB|820835795 2.2.0 / 9|2017-04-06 03:34:50|DXOSYS_2.2.0.b0134c0bb8.BIN|
|54.02 MB|819477069 2.1.0 / 3|2016-11-08 11:06:58|DXOSYS_2.1000.0000.BIN|
|92.13 MB|818977024 2.0.3 / 3|2016-09-21 08:28:58|DXOSYS_2.0121.0000.BIN|
|92.14 MB|818932499 2.0.2 / 1|2016-09-16 09:14:50|DXOSYS_2.0000.0000.BIN|
|92.13 MB|818884476 2.0.1 / 1|2016-09-13 01:03:54|DXOSYS_2.0000.0000.BIN|
|91.91 MB|818827206 2.0 / 4|2016-09-09 05:02:42|DXOSYS_2.0000.0000.BIN|
|91.91 MB|818754995 2.0 / 4|2016-09-09 05:02:42|DXOSYS_2.0000.0000.BIN|
|23.56 MB|817969728 1.4.2 / 3|2016-07-07 07:21:52|(none)|
|23.56 MB|817716583 1.4.1 / 0|2016-06-22 04:05:36|(none)|
|23.45 MB|817606558 1.4.0 / 15|2016-06-01 12:36:04|(none)|
|23.45 MB|817481674 1.4.0 / 15|2016-06-01 12:36:04|(none)|
|22.39 MB|816884422 1.3.2 / 4|2016-03-31 23:46:26|(none)|
|22.27 MB|816699353 1.3.1 / 2|2016-03-10 06:48:00|(none)|
|22.27 MB|816534976 1.3 / 14|2016-02-23 05:31:24|(none)|
|18.59 MB|816011630 1.2.1 / 4|2016-01-12 02:04:42|(none)|
|18.59 MB|815843545 1.2.1 / 4|2016-01-12 02:04:42|(none)|
|18.59 MB|815842514 1.2.1 / 4|2016-01-12 02:04:42|(none)|
|18.59 MB|815803861 1.2.1 / 4|2016-01-12 02:04:42|(none)|
|18.59 MB|815758056 1.2.1 / 4|2016-01-12 02:04:42|(none)|
|18.6 MB|815035294 1.2 / 28|2015-11-27 01:47:06|(none)|
|18.6 MB|814870810 1.2 / 28|2015-11-27 01:47:06|(none)|
|18.6 MB|814807714 1.2 / 28|2015-11-27 01:47:06|(none)|
|18.6 MB|814793829 1.2 / 28|2015-11-27 01:47:06|(none)|
|18.6 MB|814579915 1.2 / 28|2015-11-27 01:47:06|(none)|
|18.6 MB|814232860 1.2 / 28|2015-11-27 01:47:06|(none)|
|19.06 MB|813940989 1.1.4 / 2|2015-10-21 01:06:42|(none)|
|24.86 MB|813926340 1.1.3 / 3|2015-10-12 01:39:00|(none)|
|24.86 MB|813773487 1.1.3 / 3|2015-10-12 01:39:00|(none)|
|24.86 MB|813741802 1.1.3 / 3|2015-10-12 01:39:00|(none)|
|24.86 MB|813718586 1.1.3 / 3|2015-10-12 01:39:00|(none)|
|18.99 MB|813311478 1.1.2 / 2|2015-09-15 08:06:24|(none)|
|18.79 MB|813192361 1.1.1 / 2|2015-08-28 08:51:50|(none)|
|18.79 MB|813114538 1.1 / 5|2015-08-17 08:57:02|(none)|
|18.79 MB|812585058 1.1 / 5|2015-08-17 08:57:02|(none)|
|18.79 MB|812116614 1.1 / 5|2015-08-17 08:57:02|(none)|

## 2. Android (com.dxo.one)

| Size   |App Version | Release-Date  | Contains Firmware | Comment       |
| ------ |:------:|:-----------------:|:-------------:|:-------------:|
|31,9 MB |v1.3|Mar 18, 2019|dxosys_3_2_0_267b1a9e02.bin|
|32,0 MB |v1.2|May 30, 2018|dxosys_3_2_0_12504d1481.bin|
|29,2 MB |v1.1|Feb 11, 2018|dxosys_3_0_2_1c88e7f82c.bin|
|28,2 MB |v1.0|Dec 2, 2017|dxosys_3_0_2_031007c66c.bin|
