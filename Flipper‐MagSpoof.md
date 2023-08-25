# Flipper Add-On Magspoof
<p align="center">
<img src="https://sp-ao.shortpixel.ai/client/to_webp,q_lossy,ret_img,w_570,h_614/https://electroniccats.com/wp-content/uploads/2023/07/01.Flipper-Add-On-Magspoof.jpg" width=600>
<p>



This add-on adds the function of the famous Magspoof to Flipper, we use the same components and improvements that have our versions of Magspoof, now adapted to Flipper.

Flipper Magspoof is a device that can spoof/emulate any magnetic stripe or credit card. It can work “wirelessly”, even on standard magstripe/credit card readers, by generating a strong electromagnetic field that emulates a traditional magnetic stripe card.

### ⚠️ Disclaimer ⚠️
MagSpoof is a wireless penetration testing tool intended solely for use in authorized security audits, where such usage is permitted by applicable laws and regulations. Before utilizing this tool, it is crucial to ensure compliance with all relevant legal requirements and obtain appropriate permissions from the relevant authorities.

### How does MagSpoof work?
* Allows you to store all of your credit cards and magstripes in one device
* Works on traditional magstripe readers wirelessly (no NFC/RFID required)
* Can disable Chip-and-PIN (code not included)
* Correctly predicts Amex credit card numbers + expirations from previous card number (code not included)
* Supports all three magnetic stripe tracks, and even supports Track 1+2 simultaneously
* Easy to build using Arduino or other common parts
* MagSpoof can be used as a traditional credit card and simply store all of your credit cards (and with modification, can technically disable chip requirements) in various impressive and exciting form factors, or can be used for security research in any area that would traditionally require a magstripe, such as readers for credit cards, drivers licenses, hotel room keys, automated parking lot tickets, etc.

Flipper Add-On MagSpoof use the chip TC4424:

The Flipper MagSpoof plugin uses the TC4424 chip:

This chip receives the pulses emulated by the Flipper and feeds the coil with pulses, but with a higher gain, generating a strong magnetic field. With these oscillations of the magnetic field, the magnetic stripe of your card is simulated, that is, it simulates that you are sliding your card through a card reader.

Note: it is not necessary to slide the coil of your card through a reader, placing it in the middle of the reader will simulate this slide.

You can find the datasheet here: https://ww1.microchip.com/downloads/en/DeviceDoc/21421E.pdf
