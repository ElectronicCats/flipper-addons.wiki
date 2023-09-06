<p align="center">
	<img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/5f1afe7b-b9d0-46ab-9e39-cdda5dc1a4b6" width=600>
</p>

This Add-On allows you to analyze and view IoT traffic in the Sub-GHz band. In addition to adding an extra CC1101 to our beloved Flipper adds a LoRa SX1272 chip. 
Both chips are used as transceivers. You will be able to analyze the traffic of the signals and even replicate it to the final device meant to execute a task.
This Add-On specifically works with SX1272 firmware.

## CC1101

The low-cost CC1101 sub-1 GHz transceiver is developed for very low-power wireless applications. 

A highly customizable baseband modem is included inside the RF transceiver. With a programmable data rate of up to 600 kbps, the modem supports a number of modulation types.

This device offers exceptional RF performance with high sensitivity (-116 dBm at 433 MHz and 0.6 kBaud, -112 dBm at 868 MHz and 1.2 kBaud) and low current consumption (14.7 mA at 868 MHz and 1.2 kBaud).

Frequency bands covered are 300-348 MHz, 387-464 MHz, and 779-928 MHz, and it allows programmable output power up to +12 dBm for all supported frequencies.

Read more of its characteristics in the [datasheet.](https://www.ti.com/lit/ds/symlink/cc1101.pdf)

## LoRa SX1272

This Semtech device is a Long Range, Low Power, sub-GHz half-duplex RF Transceiver.
Designed for long battery life with just 4.2 mA of active receive current consumption. It is able to transmit up to +22 dBm thanks to its integrated power amplifiers.
The continuous frequency coverage from 150 MHz to 960 MHz allows the support of all major sub-GHz ISM bands around the world.

This device is designed to comply with the physical layer requirements of the LoraWAN specification released by the [LoRa Alliance](https://lora-alliance.org/).

You can read more about all its features on its [datasheet.](https://semtech.my.salesforce.com/sfc/p/#E0000000JelG/a/2R000000Un7F/yT.fKdAr9ZAo3cJLc4F2cBdUsMftpT2vsOICP7NmvMo)

## Schematics

Find the schematics here →[FLIPPER_Subg](https://github.com/ElectronicCats/flipper-shields/tree/main/FLIPPER_Subg)
## Connecting your Add-On to Flipper

<a>
 <p align="center">
  <img src="https://github.com/ElectronicCats/flipper-shields/assets/122187221/cf1f265a-856b-4f2b-984f-56de03824cbd" height="400" />
 </p>
</a>

Use the pin headers to plug your Add-On to your Flipper.

## Testing Applications

The first step for testing the applications included in the flashed firmware is configuring your flipper to work with the Add-On.

In the main menu, go to the Sub-GHz option:

<a>
 <p align="center">
  <img src="https://github.com/ElectronicCats/flipper-shields/assets/122187221/b9b3d2e0-28c6-4092-aeb5-41b0a1f16d48" height="200" />
 </p>
</a>

In the next menu, go to Radio Settings:

<a>
 <p align="center">
  <img src="https://github.com/ElectronicCats/flipper-shields/assets/122187221/aad97e3c-d676-462b-8a29-ba5928dcd49b" height="200" />
 </p>
</a>

Change to "External Module" mode on Module:

<a>
 <p align="center">
  <img src="https://github.com/ElectronicCats/flipper-shields/assets/122187221/79fcb147-13b0-4e39-a9a9-64f49b3977e8" height="200" />
 </p>
</a>

Now you are all set to test your Sub-GHz Add-On. Let's start with the Spectrum Analyzer. You need to navigate through Apps > Sub-GHz > Spectrum Analyzer. You will see the following screen:

<a>
 <p align="center">
  <img src="https://github.com/ElectronicCats/flipper-shields/assets/122187221/30facefe-e01f-44b9-bf44-5955913d5c4f" height="200" />
 </p>
</a>

<a>
 <p align="center">
  <img src="https://github.com/ElectronicCats/flipper-shields/assets/122187221/1b3373d9-7c0c-4146-b2ae-d59a5601d61a" height="200" />
 </p>
</a>

You can use the arrow buttons on the panel to move through the different frequencies. In this example case, we are analyzing a known 315 GHz signal, so we moved to this value on the graph. Once the device triggers the signal, it is shown in the Spectrum Analyzer graph:

<a>
 <p align="center">
  <img src="https://github.com/ElectronicCats/flipper-shields/assets/122187221/d8c2d6ac-d61e-4484-b217-55e38077a5d2" height="200" />
 </p>
</a>

Now we confirm that the device is sending signals near 315 MHz frequency. Let's try with another app then. Let's suppose we want to confirm that a TPMS sensor is sending messages properly over the same frequency we just read before. We can test the TPMS reader: Apps > Sub-GHz > TPMS Reader. The following screen will show up:

<a>
 <p align="center">
  <img src="https://github.com/ElectronicCats/flipper-shields/assets/122187221/4b43c725-b6ca-4c2d-870b-8c44a2ffe36c" height="200" />
 </p>
</a>

A 433.92 MHz frequency is set by default, but it can be changed by going to Config (press the left arrow on the panel):

<a>
 <p align="center">
  <img src="https://github.com/ElectronicCats/flipper-shields/assets/122187221/042f1bb2-c766-4b6e-b389-d6ef02e60a0b" height="200" />
 </p>
</a>

In the menu above, we set the frequency to the known one. Then, going back to the Scanning screen, the signal is triggered:

<a>
 <p align="center">
  <img src="https://github.com/ElectronicCats/flipper-shields/assets/122187221/fafa6b73-82c2-44f7-bf4c-958accbc156c" height="200" />
 <div align ="center">
 <sup><sub> A little distance from the sensor</sub></sup>
 </p>
</a>

                                       
<a>
 <p align="center">
  <img src="https://github.com/ElectronicCats/flipper-shields/assets/122187221/92a6f1ea-7f10-49b5-8445-48562951d199" height="200" />
  <div align ="center">
  <sup><sub> Near the sensor </sub></sup>
 </p>
</a>

                                                  

