# SubGHz
## My Flipper crashes when using the SubGHz app
This is caused as both CS pins are enabled at the same time and the CS for the LoRa chip may be enabled first so it will crash. To avoid this, use the [Linker SubGHz](https://github.com/ElectronicCats/flipper-addons/wiki/3.-Flipper-Add%E2%80%90On:-SubGHz#linker-sub-ghz) option within the LoRa Relay app.

# Marauder / Marauder Spoof
## All .pcap files are empty
This is caused due to an incorrect configuration of the UART pins, which enables the communication with the Flipper. Using the firmware file published in the [Flipper Add-On Marauder](https://github.com/ElectronicCats/flipper-shields/wiki/2.-Flipper-Add%E2%80%90On:-Marauder-%E2%80%90-Marauder-Spoof) section, you must be able to correctly save the logs of Marauder.

# I need a case for my board.
You can find the 3D STL files for 3D printing in the below links:
- [Marauder](https://github.com/ElectronicCats/flipper-addons/tree/main/case/MARAUDER)
- [SubGHz](https://github.com/ElectronicCats/flipper-addons/tree/main/case/FLIPPER_Subg)
- [MagSpoof](https://github.com/ElectronicCats/flipper-addons/tree/main/case/FLIPPER_MAGSPOOF)

# My question is not here! 😶‍🌫️
You can always contact our Support Team by sending us a request on our [Contact Us](https://electroniccats.com/contact/) page