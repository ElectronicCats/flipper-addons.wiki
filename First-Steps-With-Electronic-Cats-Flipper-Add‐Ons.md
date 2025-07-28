Here you will find the installation guide to make the Add-Ons work and more information about the Flipper Add-Ons!

# Flipper GPIO pins and Add-Ons

Flipper's GPIO pins (General Purpose Input/Output) are a way to control external devices. These pins can be used to control the on/off state of devices, read data from devices, or send data to devices.

<p align="center">
	<img src="https://images.archbee.com/3StCFqarJkJQZV-7N79yY/rDj495vJHGg8Ae5H_4vdo_image.png?format=webp&width=1280" width=500>
</p>

Addons are electronic devices that can be connected to the Flipper to add new features. Addons connect to the Flipper's GPIO pins.

# Flipper Firmware

Flipper comes with a default and official firmware that includes really useful and funny features, but this firmware limits us to the default applications.

While the apps can work with any firmware, official or custom, as long as it uses the same API version the apps were compiled with, we highly recommend using the Unleashed firmware due to its reliability and because some apps are already included.

## Flash _**Unleashed**_ firmware

### 1. Download and install _qFlipper_
There are two ways to install a different firmware to the Flipper, the _qFlipper_ tool or via the Mobile App. We highly recommend you perform this update with the qFlipper tool, which can be downloaded from the official Flipper Zero website here: 
* https://flipperzero.one/update
 
<p align="center">
	<img src="https://thumb.tildacdn.com/tild3461-3238-4636-a366-623436363035/-/resize/544x/-/format/webp/mainpic_1.png" width=500>
</p>

### 2. Download the latest version of the _Unleashed_ firmware.

This firmware adds new features and improvements to the original firmware components, with almost no UI changes. With this customized firmware, you will have all the apps needed to make Electronic Cats Flipper Shields work easily.

You can find the latest version of the firmware in the official GitHub repository here: [Unleashed Firmware by DarkFlippers](https://github.com/DarkFlippers/unleashed-firmware/releases/)

You may find different variants of the same release. We recommend you read the meaning of each variant. The variant recommended and used for this guide is the variant `n` and `e`.

### 3. Time to flash.

1. Open _**qFlipper**_

<p align="center">
	<img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/d4fc4d49-661e-48ed-a55a-7b8300d9bbd0" width=600>
</p>

2. Connect your Flipper via USB to the computer. If qFlipper cannot recognize it, close any other software instance that may use the Flipper, like the Web Updater.

<p align="center">
	<img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/cc807a6c-fe07-4fcd-b8fc-e37f36983de2" width=600>
</p>


***

**Hey! Stop here, it's Dangerous to go alone! Read this.** \
**_qFlipper_** allows you to back up and restore your firmware. If in doubt, back up!

Go to the _Advance Control_ section and then use the Backup & Restore tools

<p align="center">
	<img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/27c5e253-bc5b-4b37-b8ae-4810193511b8" width=600>
</p>

Now you can continue.

***

3. Click on _**Install from file**_

<p align="center">
	<img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/8a55c0b7-516c-4c63-a928-b752a4107d39" width=600>
</p>

4. Navigate to the folder path containing the firmware file and open the file.
5. A pop-up window will appear, indicating that the file will be flashed to the flipper, click on **_INSTALL_**.

<p align="center">
	<img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/df5d1b47-5a05-435a-9431-2747499994cb" width=600>
</p>

6. The installation will start immediately.

<p align="center">
	<img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/31fd8f3d-49da-45a9-bac0-221ce1baf9bc" width=600>
</p>

7. Wait for the installation to end.
8. You are done! 

<p align="center">
	<img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/715bbb62-b311-4e8c-83ed-7d53c92be8ff" width=600>
</p>

## Finding the Apps

1. Unlock your Flipper.

<p align="center">
	<img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/65ef9074-5b90-4855-be9c-5c22af18e73b" width=400>
</p>

2. Press the central pad button. Go to Apps.

<p align="center">
	<img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/6c83ca0f-9d72-4940-a3e7-dc3e54036c41" width=400>
</p>

3. In the Apps folder, open the **_GPIO_** folder.

>[!NOTE]
>Electronic Cats developed apps will be located in your chosen installation path.

<p align="center">
	<img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/1ab758ce-e5b6-4f0d-a678-b23dccfa3085" width=400>
</p>

4. Open whichever app you want!

<p align="center">
	<img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/5be50d4a-6de3-4488-b624-fa09511f2f53" width=400>
<img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/798302a8-f11d-4884-bd0e-3359bc40f92b" width=400>
</p>

