<p align="center">
	<img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/57f0e72d-e7b1-4538-8aaf-9c5c2a05b529" width=600>
</p>

This Add-On emerges from the fusion of our renowned MagSpoof variant with the ESP32-S3 module, seamlessly infused with the Marauder. A suite of WiFi/Bluetooth offensive and defensive tools, all meticulously tailored for the ESP32 platform.

This Add-On incorporates the renowned MagSpoof functionality into the Flipper system. Leveraging identical components and enhancements that define our distinct MagSpoof iterations, these elements have been expertly adapted to seamlessly integrate with the Flipper platform.

ESP32-S3 supports a 2.4 GHz Wi-Fi (802.11 b/g/n) with 40 MHz of bandwidth support. The Bluetooth Low Energy subsystem supports long-range through Coded PHY and advertisement extension. It also supports higher transmission speed and data throughput, with 2 Mbps PHY. Both Wi-Fi and Bluetooth LE have superior RF performance that is maintained even at high temperatures.

# Schematics
Find the Marauder Spoof schematics here: [MARAUDER_SPOOF](https://github.com/ElectronicCats/flipper-shields/tree/main/MARAUDER_SPOOF)

## Buttons on Marauder Spoof Add-On
The buttons on the Add-On are only useful to reset the ESP32 module and enter the bootloader mode. Resetting the board is possible using the option Reboot in the Marauder menu. 

Bootloader mode is used to update the ESP32-S3 firmware here: [Update the ESP32-S3 Marauder Firmware](https://github.com/ElectronicCats/flipper-shields/wiki/Flipper-Add%E2%80%90On%3A-Marauder-Spoof/#update-the-esp32-s3-marauder-firmware)

##  Marauder Spoof Shield Case
Need a case for your Marauder Spoof shield? [@Gino-Tonic](https://github.com/Gino-Tonic) has shared with us his 3D-designed case ready to be printed. You can find and download the STL file [HERE](https://github.com/ElectronicCats/flipper-shields/issues/2). Go and thank Gino!

# How does MagSpoof work?
* Store all of your credit cards and mag stripes in one device.
* Works on traditional mag stripe readers wirelessly (no NFC/RFID required).
* Can disable Chip-and-PIN (code not included).
* Supports all three magnetic stripe tracks, and even supports Track 1+2 simultaneously.
* Simulates the swiping of a magnetic stripe card, either in one direction or in the opposite direction.
* MagSpoof can be used as a traditional credit card and simply store all of your credit cards (and with modification, can technically disable chip requirements) in various impressive and exciting form factors, or can be used for security research in any area that would traditionally require a mag stripe, such as readers for credit cards, drivers licenses, hotel room keys, automated parking lot tickets, etc.

For more information visit the MagSpoof section here: [Flipper Add-On: MagSpoof](https://github.com/ElectronicCats/flipper-shields/wiki/Flipper-Add%E2%80%90On:-MagSpoof)

# What Marauder can do?

WiFi attacks encompass the deliberate broadcasting of WiFi data using the ESP32 Marauder. Tailored WiFi packets are generated to achieve distinct transmission objectives. 

## Marauder menu explanation

Marauder application has different options and menus that may be confusing, here you will find a brief description of each option in the Marauder application. Some option names explain the function itself.

First let's get into the Marauder application, go to `Apps > GPIO > [ESP32] WiFi Marauder`, you can visualize these steps in the [Finding the Apps section](https://github.com/ElectronicCats/flipper-shields/wiki/First-Steps-With-Electronic-Cats-Flipper-Shields#finding-the-apps).

> Note: To save the changes use the **save** button on the flipper keyboard!

### 1. View Log from
With this option, you can see the log of the attacks, configuration, and more you have made using the Marauder app.

### 2. Scan
Does a scan of wireless access points and saves them to a list to be used in future operations.

### 3. SSID
Generate or remove SSIDs for beacon spam attacks. In this menu you will have three additional options:

* **add rand**: which stands for add random, generate random SSIDs, and add them to the SSID list.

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
Get the full list of access points scanned or SSIDs added with [ssid](https://github.com/ElectronicCats/flipper-shields/wiki/Flipper-Add-On:-Marauder-Spoof#3-ssid). Each access point, ssid or station listed is linked to a list number, this will allow us to select an item from a list for future attacks. In this menu you will have three additional options:

* **ap**: list of access points.
* **ssid**: list of ssids added with ssid.

<p align="center">
	<img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/7f5b7282-3014-4560-9265-688386544df5" width=400>
        <div align="center">
         <sup><sub>Example: ecats SSID listed previously added with ssid</sub></sup>
        </div>
</p>

* **station**: list of stations.

### 5. Select
Select or deselect access points and/or stations for targeted attacks. You must provide a comma-separated list of indices of the desired access points and/or stations from [list](https://github.com/ElectronicCats/flipper-shields/wiki/Flipper-Add-On%3A-Marauder-Spoof/#4-list). Same as list you can select an item in the AP, SSIDs or stations lists.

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
Transmit WiFi frames with specific targets or broadcasts. In this menu you will have three additional options:

* **deauth**: in a de-authentication attack, a target access point is specified as the source address of each de-authentication frame sent. The destination address of these frames is set to broadcast. The intention is for all stations connected to the target access point to be removed from that network.
Before executing a deauth flood attack on the ESP32 Marauder, you must build a list of available access points and select which access points to target. See [Scan](https://github.com/ElectronicCats/flipper-shields/wiki/Flipper-Add-On%3A-Marauder-Spoof#2-scan) and [select](https://github.com/ElectronicCats/flipper-shields/wiki/Flipper-Add-On%3A-Marauder-Spoof/#5-select) for more details on how to build a target list.

Once a proper target list has been built, a deauth attack can be executed.

* **probe**: It broadcasts a lot of probe requests with a selected AP or SSID. This can be used to confuse probe request sniffers. Before executing a probe request flood attack on the ESP32 Marauder, you must build a list of available access points and select which access points to target. See [Scan](https://github.com/ElectronicCats/flipper-shields/wiki/Flipper-Add-On%3A-Marauder-Spoof#2-scan) and [select](https://github.com/ElectronicCats/flipper-shields/wiki/Flipper-Add-On%3A-Marauder-Spoof/#5-select) for more details on how to build a target list.

Once a proper target list has been built, a probe request flood can be executed.

* **rickroll**: broadcasts a lot of access points with sections of the well-known song. :trollface: 

### 8. Evil Portal
Not working for the MarauderSpoof Add-On
In case you are curious about what this does, visit [evilportal](https://github.com/justcallmekoko/ESP32Marauder/wiki/evilportal).

### 9. Beacon Spam
List Beacon Spam is a method of beacon spam where beacon frames are constructed from a list of AP or SSIDs provided by the user and then broadcasted to all stations in range. In this case, the MarauderSpoof will spam a list of AP using the names in AP list, SSID list, or a random list.

### 10. Sniff
Marauder automatically cycles through channels to capture as much traffic as possible. In this menu you will have eight additional options:
* **beacon**: Sniffs and displays information on beacon frames transmitted from access points. Beacon frames contain important information about access points. 
* **deauth**: Sniff and display de-authentication frames on the screen.
* **pmkid**: Sniffs and displays captured pmkid/eapol frames sent during WiFi authentication sessions. Unlike other sniffing functions, the raw frame data is displayed on screen.
* **probe**: Sniff and display captured WiFi traffic and harvest probe requests sent from surrounding WiFi clients against any network.
* **pwn**: Sniffs and displays information from beacon frames sent by the [Pwnagotchi](https://pwnagotchi.ai/). The Pwnagotchi sends beacon frames to advertise its presence to other Pwnagotchis. These packets contain information about the Pwnagotchi.
* **raw**: Sniffs and displays information of transmitted frames with no format.
* **bt**, **skim**: uses Bluetooth and is not supported by the Flipper Marauder app.

### 11. Signal monitor
Shows changes in signal strength as long as the RSSI value changes by 5. Only access points marked as "selected" will be tracked. While scanning, channels are hopped once every second.

### 12. Channel
Gets or sets the channel of the WiFi interface.
* **get**: shows the current channel.
* **set**: Set the channel to the defined.

### 13. LED
Not working for Flipper Add-On Marauder Spoof.

### 14. Settings
Display and manage settings for the ESP32 Marauder firmware. For more information on the available settings, see [Marauder Settings](https://github.com/justcallmekoko/ESP32Marauder/wiki/marauder-settings).

### 15. Update
Not working for Flipper Add-On Marauder Spoof.

### 16. Reboot
Soft reset of the ESP32.

### 17. Help
Shows the full list of commands and their available arguments.

### 18. Scripts
Write your scripts to perform multiple Marauder functions and run them with a simple click.

### 19. Save to flipper sdcard
Allow to save the logs in the flipper SD card, recommended to activate both options.

## Marauder examples
Here you will find a set of examples showing the capabilities of the Marauder Spoof, however, you can try using the different menus in the Marauder app to get more play out of Marauder.

### Rickroll
1. Go to [attack](https://github.com/ElectronicCats/flipper-shields/wiki/Flipper-Add-On%3A-Marauder-Spoof/_edit#7-attack) and select rickroll.

<p align="center">
        <img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/65b879ea-58f4-49de-bb53-ce5b12c4be40" width=400>
        <img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/6230879d-26a7-4854-aca5-49c78ec89a1a" width=400>
</p>

2. Open the WiFi settings on another device and you'll find networks created by Maruader named after snippets of lyrics from the song [Never Gonna Give You Up](https://www.youtube.com/watch?v=dQw4w9WgXcQ).

<p align="center">
        <img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/c0ed76ca-a6b9-410a-bf3f-2412cae935e5" width=300>
        <img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/d6333f24-c4c1-43cc-8a04-b1848f326174" width=300>
</p>

### Beacom spam AP list
1. Scan the AP near to you using [Scan](https://github.com/ElectronicCats/flipper-shields/wiki/Flipper-Add-On%3A-Marauder-Spoof/_edit#2-scan) > ap

<p align="center">
        <img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/9dfbf90b-9cd7-4e24-9b14-f272a68f77e8" width=400>
        <img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/7de09279-8d5f-492c-a3b9-fbbb53c7cdc4" width=400>
</p>

2. Go to [Beacon Spam](https://github.com/ElectronicCats/flipper-shields/wiki/Flipper-Add-On%3A-Marauder-Spoof/_edit#9-beacon-spam) > ap list

<p align="center">
        <img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/57b1b6a3-a3da-402c-aa4a-da3ee5bd82a9" width=400>
        <img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/133ba343-6cb7-4562-bf03-c91bab7eda3a" width=400>
</p>

3. Now there is a spam attack broadcasting new APs using the names of the APs saved in Step 1.

<p align="center">
        <img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/1e924fc3-df8d-4163-a27d-5e54d39d57a1" width=300>
        <img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/607c922a-6fe6-4ccc-b15d-7ba1e9d27c7d" width=300>
<div align="center">
        <sup><sub>Several EC_HQ APs appeared after starting the spam attack</sub></sup>
</div>
</p>


## Update the ESP32-S3 Marauder firmware.
**It is important to keep the Marauder updated to the latest version to ensure the correct functionality.**

As in other applications, the ESP32-S3 module is not the main MCU when using it with a flipper. This means that the firmware updates should be done using the USB-C port on the Add-On. These updates will assure a better performance and correct functionality of the Marauder applications. 

> **Note**: All the processes and tools are taken from the GitHub repository [justcallmekoko/ESP32Marauder](https://github.com/justcallmekoko/ESP32Marauder).

Follow the next steps to perform firmware updates:

1. Go to the [ESPWEBTOOL](https://esp.huhn.me/).

<p align="center">
	<img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/ed20b8b6-321a-4d0c-8ff8-6ee6ca2b147e" width=900>
</p>

2. Attach the Marauder Spoof Add-On to the flipper. 

3. Plug the USB cable into the USB-C port of the Add-On, and click connect. A pop-up menu will appear, select the correct board and port.

<p align="center">
	<img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/01a3a579-4aad-4cbe-b7d8-7e76d97bad2f" width=600>
</p>

4. Perform the following combination of buttons while the board is attached and plugged in to enter bootloader mode: 
   * Press and hold the GPIO button.
   * Press Reset and release it.
   * Release the GPIO button.

5. Use the following table to select the appropriate files and place them at the corresponding addresses.

|            |  Flipper Zero Multi Board S3 | 
| ---------- | -------------------------------- |
|Bootloader|[0x0](https://github.com/justcallmekoko/ESP32Marauder/raw/master/FlashFiles/FlipperZeroMultiBoardS3/esp32_marauder.ino.bootloader.bin)|
|Partitions|[0x8000](https://github.com/justcallmekoko/ESP32Marauder/raw/master/FlashFiles/FlipperZeroMultiBoardS3/esp32_marauder.ino.partitions.bin)|
|Boot App|[0xE000](https://github.com/justcallmekoko/ESP32Marauder/raw/master/FlashFiles/FlipperZeroMultiBoardS3/boot_app0.bin)|
|Firmware|[0x10000](https://github.com/ElectronicCats/ESP32Marauder/blob/master/esp32_marauder/esp32_marauder.ino.esp32s3.bin)|

### Special Firmware mod file for Electronic Cats Flipper Add-On: Marauder Spoof
> [!IMPORTANT]
> If you want to make the function Save on flipper's SD card option, you may want to use this `.bin` [firmware file](https://github.com/ElectronicCats/ESP32Marauder/blob/master/esp32_marauder/esp32_marauder.ino.esp32s3.bin) and interchange it for the firmware file of the above table.

> **Note:** You can find the table and files updated to the latest version on the original wiki repository here: [justcallmekoko/ESP32Marauder/wiki/update-firmware/](https://github.com/justcallmekoko/ESP32Marauder/wiki/update-firmware), use the files and addresses listed for _Flipper Zero MultiBoard S3_.

<p align="center">
	<img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/60689e78-99ff-41f2-aace-d2bd90d8582c" width=900>
</p>

6. Click on _PROGRAM_. A confirmation pop-up window will appear, click on _CONTINUE_.

7. The update will start immediately. **Do not disconnect the USB cable or detach the Add-On from the flipper while updating**.
8. Once the update has been finalized, press the reset button.

<p align="center">
	<img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/c3d0632e-5765-44a0-a9a0-c17c51f61770" width=900>
</p>

Now you can unplug the USB cable and you are ready!


