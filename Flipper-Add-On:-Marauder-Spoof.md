<p align="center">
	<img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/57f0e72d-e7b1-4538-8aaf-9c5c2a05b529" width=600>
</p>

This add-on emerges from the fusion of our renowned Magspoof variant with the ESP32-S3 module, seamlessly infused with the Marauder. A suite of WiFi/Bluetooth offensive and defensive tools, all meticulously tailored for the ESP32 platform.

This add-on incorporates the renowned Magspoof functionality into the Flipper system. Leveraging identical components and enhancements that define our distinct Magspoof iterations, these elements have been expertly adapted to seamlessly integrate with the Flipper platform.

ESP32-S3 supports a 2.4 GHz Wi-Fi (802.11 b/g/n) with 40 MHz of bandwidth support. The Bluetooth Low Energy subsystem supports long range through Coded PHY and advertisement extension. It also supports higher transmission speed and data throughput, with 2 Mbps PHY. Both Wi-Fi and Bluetooth LE have superior RF performance that is maintained even at high temperatures.

## Need a case for your Marauder Spoof Shield?
[@Gino-Tonic](https://github.com/Gino-Tonic) has shared with us his 3D designed case ready to be printed. You can find and download the STL file in this repository [issue #2](https://github.com/ElectronicCats/flipper-shields/issues/2). Go and thank Gino!

# What Marauder can do?

WiFi attacks encompass the deliberate broadcasting of WiFi data using the ESP32 Marauder. Tailored WiFi packets are generated with the purpose of achieving distinct transmission objectives. 

## Marauder menu explanation

Marauder application has different options and menus that may be confusing, here you will find a brief description of each option in the Marauder application. Some options names explain the function itself.

First let's get in the Marauder application, go to `Apps > GPIO > [ESP32] WiFi Marauder`, you can visualize these steps in the [Finding the Apps section](https://github.com/ElectronicCats/flipper-shields/wiki/First-Steps-With-Electronic-Cats-Flipper-Shields#finding-the-apps).

> Note: to save the changes use the **save** button in the flipper keyboard!

### 1. View Log from
With this option you can see the log of the attacks, configuration and more you have made using the Marauder app.

### 2. Scan
Does a scan of wireless access points and saves them to a list to be used in future operations.

### 3. SSID
Generate or remove SSIDs for beacon spam attacks. In this menu you will have three additional options:

* **add rand**: which stands for add random, generate random SSIDs and adds them to the SSID list.

<p align="center">
	<img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/d70d2574-2134-430a-b2b5-caaf6e7fb670" width=400>
        <div align="center">
         <sup><sub>Example: Generates 4 random SSIDs</sub></sup>
        </div>
</p>

* **add name**: generates an SSID with the name defined and adds it to the list.

<p align="center">
	<img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/ba159c15-3bb5-42e3-a419-2c977ec721d8" width=400>
        <div align="center">
         <sup><sub>Example: Generates an SSID named “ecats” and adds it to the list</sub></sup>
        </div>
</p>

* **remove**: remove the SSID in the defined index number from the list of SSIDs.

<p align="center">
	<img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/4fa87cf2-4891-44ab-84c7-e6d6e20904bc" width=400>
        <div align="center">
         <sup><sub>Example: Removes SSID at index 2 from the list of SSIDs</sub></sup>
        </div>
</p>

### 4. List
Get full list of access points scanned or SSIDs added with [ssid](https://github.com/ElectronicCats/flipper-shields/wiki/Flipper-Add-On:-Marauder-Spoof#3-ssid). Each access point, ssid or station listed is linked to a list number, this will allow us to select an item from a list for future attacks. In this menu you will have three additional options:

* **ap**: list of access point.
* **ssid**: list of ssids added with ssid.

<p align="center">
	<img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/7f5b7282-3014-4560-9265-688386544df5" width=400>
        <div align="center">
         <sup><sub>Example: ecats SSID listed previously added with ssid</sub></sup>
        </div>
</p>

* **station**: list of stations.

### 5. Select
Select or deselect access points and/or stations for targeted attacks. You must provide a comma separated list of indices of the desired access points and/or stations from [list](https://github.com/ElectronicCats/flipper-shields/wiki/Flipper-Add-On%3A-Marauder-Spoof/#4-list). Same as list you can select an intem in the ap, SSIDs or stations lists.

<p align="center">
	<img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/e18006be-ebb3-4759-b9e0-920a5e40e7d9" width=400>
        <img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/06c1f837-dd00-4760-b0e0-7f9d6acbd8d4" width=400>
        <img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/09a95229-9af2-4763-9aae-effef4a936f9" width=400>
        <div align="center">
         <sup><sub>Example: ecats SSID selected by indicating position 0 in the SSID list, then unselected by indicating the same number</sub></sup>
        </div>
</p>

### 6. Clear list
Clears the list of scanned access points or SSIDs from [Scan](https://github.com/ElectronicCats/flipper-shields/wiki/Flipper-Add-On%3A-Marauder-Spoof#2-scan), and [ssid](https://github.com/ElectronicCats/flipper-shields/wiki/Flipper-Add-On%3A-Marauder-Spoof/#3-ssid). It is important to note if the list of access points is cleared, the list of stations will be cleared as well.

### 7. Attack 
Transmit WiFi frames with specific target or broadcast.In this menu you will have three additional options:

* **deauth**: in a deauthentication attack, a target access point is specified as the source address of each deauthentication frame sent. The destination address of these frames is set to broadcast. The intention is for all stations connected to the target access point to be removed from that network.
Before executing deauth flood attack on the ESP32 Marauder, you must build a list of available access points and select which access points to target. See [Scan](https://github.com/ElectronicCats/flipper-shields/wiki/Flipper-Add-On%3A-Marauder-Spoof#2-scan) and [select](https://github.com/ElectronicCats/flipper-shields/wiki/Flipper-Add-On%3A-Marauder-Spoof/#5-select) for more details on how to build a target list.

Once a proper target list has been built, a deauth attack can be executed.

* **probe**: it broadcasts a lot of probe requests with a selected AP or SSID. This can be used to confuse probe request sniffers. Before executing probe request flood attack on the ESP32 Marauder, you must build a list of available access points and select which access points to target. See [Scan](https://github.com/ElectronicCats/flipper-shields/wiki/Flipper-Add-On%3A-Marauder-Spoof#2-scan) and [select](https://github.com/ElectronicCats/flipper-shields/wiki/Flipper-Add-On%3A-Marauder-Spoof/#5-select) for more details on how to build a target list.

Once a proper target list has been built, a probe request flood can be executed.

* **rickroll**: broadcasts a lot of access points with sections of the well-known song. :trollface: 





* Beacon Spam List. The ESP32 has the ability to send WiFi packets that are meticulously designed. In an occurrence of a beacon spam list attack, the ESP32 transmits beacon frames for every SSID present in its compilation of SSIDs.

* Beacon Spam Random. The ESP32 possesses the capacity to dispatch WiFi packets that have been intricately designed. In the context of a beacon spam random attack, beacons are rapidly disseminated to all nearby devices with the intention of overwhelming their lists of accessible networks by introducing invalid access points.

* Rick Roll Beacon. The ESP32 has the capability to send WiFi packets that are deliberately customized. In the context of a Rick Roll Beacon attack, meticulously crafted beacon frames are emitted with the intention of showcasing the lyrics of “Never Gonna Give You Up” by Rick Astley in the network listings of devices within the transmission's proximity.

## How does Marauder works?
You can find a list of the workflow examples in the original Marauder repository to understand the process for carrying out various attacks and other admin actions. 

* [justcallmekoko/ESP32Marauder/wiki/workflow-examples/](https://github.com/justcallmekoko/ESP32Marauder/wiki/workflow-examples)

Also, you can see Marauder's capabilities here: 
* [justcallmekoko/ESP32Marauder/wiki/wifi/](https://github.com/justcallmekoko/ESP32Marauder/wiki/wifi)

It is important to keep the Marauder updated to the latest version to ensure the correct functionality.

## Update the ESP32-S3 Marauder firmware.
As other applications, the ESP32-S3 module is not the main MCU when using it with flipper. This means that the firmware updates should be done using the USB-C port on the add-on. This updates will assure a better performance and correct functionality of the Marauder applications. 

> **Note**: all the process and tools are taken from the GitHub repository [justcallmekoko/ESP32Marauder](https://github.com/justcallmekoko/ESP32Marauder).

Follow the next steps to perform firmware updates:

1. Go to the [ESPWEBTOOL](https://esp.huhn.me/).

<p align="center">
	<img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/ed20b8b6-321a-4d0c-8ff8-6ee6ca2b147e" width=900>
</p>

2. Attach the Marauder Spoof add-on to the flipper. 

3. Plug the USB cable to the USB-C port of the Add-on, click connect. A pop-up menu will appear, select the correct board and port.

<p align="center">
	<img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/01a3a579-4aad-4cbe-b7d8-7e76d97bad2f" width=600>
</p>

4. Perform the following combination of buttons while the board is attached and plugged to enter bootloader mode: 
   * Press and hold GPIO button.
   * Press Reset and release it.
   * Release the GPIO button.

5. Use the following table to select the appropriate files and place them at the corresponding addresses.

|            |  Flipper Zero Multi Board S3 | 
| ---------- | -------------------------------- |
|Bootloader|[0x0](https://github.com/justcallmekoko/ESP32Marauder/raw/master/FlashFiles/FlipperZeroMultiBoardS3/esp32_marauder.ino.bootloader.bin)|
|Partitions|[0x8000](https://github.com/justcallmekoko/ESP32Marauder/raw/master/FlashFiles/FlipperZeroMultiBoardS3/esp32_marauder.ino.partitions.bin)|
|Boot App|[0xE000](https://github.com/justcallmekoko/ESP32Marauder/raw/master/FlashFiles/FlipperZeroMultiBoardS3/boot_app0.bin)|
|Firmware|[0X10000](https://github.com/justcallmekoko/ESP32Marauder/releases/latest)|

> **Note:** You can find the table and files updated to the latest version on the original wiki repository here: [justcallmekoko/ESP32Marauder/wiki/update-firmware/](https://github.com/justcallmekoko/ESP32Marauder/wiki/update-firmware), use the files and addresses listed for _Flipper Zero MultiBoard S3_.

<p align="center">
	<img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/60689e78-99ff-41f2-aace-d2bd90d8582c" width=900>
</p>

6. Click on _PROGRAM_. A confirmation pop-up window will appear, click on _CONTINUE_.

7. The update will start immediately. **Do not disconnect the USB cable or detach the add-on from the flipper while updating**.
8. Once the update has finalized, press the reset button.

<p align="center">
	<img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/c3d0632e-5765-44a0-a9a0-c17c51f61770" width=900>
</p>

Now you can unplug the USB cable and you are ready!

# How does Magspoof work?
* Store all of your credit cards and mag stripes in one device.
* Works on traditional mag stripe readers wirelessly (no NFC/RFID required).
* Can disable Chip-and-PIN (code not included).
* Supports all three magnetic stripe tracks, and even supports Track 1+2 simultaneously.
* Simulates the swiping of a magnetic stripe card, either in one direction or in the opposite direction.
* Magspoof can be used as a traditional credit card and simply store all of your credit cards (and with modification, can technically disable chip requirements) in various impressive and exciting form factors, or can be used for security research in any area that would traditionally require a mag stripe, such as readers for credit cards, drivers licenses, hotel room keys, automated parking lot tickets, etc.

For more information visit the Magspoof section here: [Flipper Add-On: Magspoof](https://github.com/ElectronicCats/flipper-shields/wiki/Flipper-Add-On:-MagSpoof)
