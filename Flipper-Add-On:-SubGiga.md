<p align="center">
	<img src="https://github.com/ElectronicCats/flipper-shields/assets/107638696/5f1afe7b-b9d0-46ab-9e39-cdda5dc1a4b6" width=600>
</p>

This addon allows us to analyze and view IoT traffic in the Sub-GHz band. In addition to adding an extra CC1101 to our beloved Flipper adds a LoRa SX1272 chip. 
Both chips are used as transceivers. You will be able to analyze the traffic of the signals and even replicate it to the final device meant to execute a task.

## CC1101

The low-cost CC1101 sub-1 GHz transceiver is developed for very low-power wireless applications. 

A highly customizable baseband modem is included inside the RF transceiver. With a programmable data rate of up to 600 kbps, the modem supports a number of modulation types.

This device offers exceptional RF performance with high sensitivity (-116 dBm at 433 MHz and 0.6 kBaud, -112 dBm at 868 MHz and 1.2 kBaud) and low current consumption (14.7 mA at 868 MHz and 1.2 kBaud).

Frequency bands covered are 300-348 MHz, 387-464 MHz, and 779-928 MHz, and it allows programmable output power up to +12 dBm for all supported frequencies.

Read more of its characteristics in the [datasheet.](https://www.ti.com/lit/ds/symlink/cc1101.pdf)

## LoRa SX1262

This Semtech device is a Long Range, Low Power, sub-GHz half-duplex RF Transceiver.
Designed for long battery life with just 4.2 mA of active receive current consumption. It is able to transmit up to +22 dBm thanks to its integrated power amplifiers.
The continuous frequency coverage from 150 MHz to 960 MHz allows the support of all major sub-GHz ISM bands around the world.

This device is designed to comply with the physical layer requirements of the LoraWAN specification released by the LoRa Alliance.

You can read more about all its features on its [datasheet.](https://semtech.my.salesforce.com/sfc/p/#E0000000JelG/a/2R000000Un7F/yT.fKdAr9ZAo3cJLc4F2cBdUsMftpT2vsOICP7NmvMo)

## Schematics

Find the schematics here → https://github.com/ElectronicCats/flipper-shields/tree/main/FLIPPER_Subg

## Connecting your Add-On to Flipper

## Testing Applications

The first step for testing the applications included in the flashed firmware is configuring your flipper to work with the Add-On.

In the main menu, go to the Sub-GHz option:

<a>
 <p align="center">
  <img src="https://github.com/ElectronicCats/flipper-shields/assets/122187221/b9b3d2e0-28c6-4092-aeb5-41b0a1f16d48" height="300" />
 </p>
</a>

