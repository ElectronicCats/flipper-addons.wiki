<p align="center">
<img src="https://github.com/ElectronicCats/flipper-shields/assets/44976441/ae4eff6c-743c-44c2-b9fe-d8a746fea47f" width=600>
<p>


This add-on adds the function of the famous Magspoof to Flipper, we use the same components and improvements that have our versions of Magspoof, now adapted to Flipper.

Flipper Magspoof is a device that can spoof/emulate any magnetic stripe or credit card. It can work “wirelessly”, even on standard magstripe/credit card readers, by generating a strong electromagnetic field that emulates a traditional magnetic stripe card.

### ⚠️ Disclaimer ⚠️
MagSpoof is a wireless penetration testing tool intended solely for use in authorized security audits, where such usage is permitted by applicable laws and regulations. Before utilizing this tool, it is crucial to ensure compliance with all relevant legal requirements and obtain appropriate permissions from the relevant authorities.

## How does MagSpoof work?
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

## How does a magstripe work?
Magnetic Stripes Card (magstripes Cards) work in a peculiar way, it work with small magnetic stripes, which when read generate different information, which is divided into tracks, which vary according to the card.

Financial cards with magnetic strips can have up to three tracks, however, credit cards only have two tracks (Tracks 1 and 2). Track 2 stores fewer bits than Track 1, so it has a lower linear density (bits per inch).


![image](https://github.com/ElectronicCats/flipper-shields/assets/44976441/05befab3-f3e0-411e-b560-e569d2bdfd52)

As is visible on the above card picture, there are written bits above the strips. Two solid stripes represent a binary 1 and a stripe followed by a space represent a binary 0. First, let us flip the card 180 degrees (looking at it upside down), and read it as least significant bit first. We ignore all the initial 0's until the very first 1.

Track 2 is 5 bits per character, the least significant bit first, and the 5th bit is an odd parity bit. By taking each 5 bits and reading the first 4 bits, it is possible to extract the credit card number (and other data, such as expiration date, discretionary data, CVV/CVC/CSC/CID/CAV depending on card type).

Making a comparison with the numbers in the front of the card, they are the same as these shown in the picture above.

Front of card:

![image](https://github.com/ElectronicCats/flipper-shields/assets/44976441/b8f73c7d-db42-4874-9692-b3ae63031b51)

## First steps with the Flipper Add-On Magspoof
Note: You have to have the Flipper Unleashed Firmware installed, if you do not have it yet, please follow the [First Steps With Electronic Cats Flipper Shields](https://github.com/ElectronicCats/flipper-shields/wiki/First-Steps-With-Electronic-Cats-Flipper-Shields).

To emulate your card, you will need to obtain the tracks with a magnetic stripes reader.

### **1. Obtain information about the tracks on your magstripe.**
Obtaining the information about the tracks on your magstripe is easier than dipping the card into an iron oxide bag. You can use a card reader.

Note 1: The card reader is not included with the purchase of the MagSpoof.

Note 2: We recommend you set your keyboard language to English, to obtain the chain of characters within the proper format.

Connect your card reader with a USB cable to the computer.

Open a notepad application on your computer.

![image](https://github.com/ElectronicCats/flipper-shields/assets/44976441/c9746b1c-9e23-4702-b08f-a67ae90986e6)

Swipe your card through the card reader, so the magstripe will be read. Notice that a chain of characters will appear on the Notepad. These characters correspond to the data read from tracks 1 and 2 on the magstripe. Keep an eye on them, you will need them in the following steps.

![image](https://github.com/ElectronicCats/flipper-shields/assets/44976441/0f062547-33ed-4871-a692-18eb2dac738d)

![image](https://github.com/ElectronicCats/flipper-shields/assets/44976441/34df4c1c-1b03-48eb-bcfa-478630b97e4c)

Maybe you are asking yourself which characters of the obtained chain stand for track 1 and which for track 2. Let us compare track 1 in the code against the read characters

![image](https://github.com/ElectronicCats/flipper-shields/assets/44976441/cbca534f-cf09-4db4-b1c5-05bbcf851e79)

Quotation marks should be omitted since they only announce a character chain in the code. Note that the chain begins with %B, just like the example in the code. Then we have alphanumeric and some special characters; we need to take the characters read before the semicolon. You do not need to erase any of the blank spaces that maybe will appear. We have successfully obtained Track 1.

Track 2 is conformed with the rest of the characters obtained, starting from the semicolon to the question mark.

![image](https://github.com/ElectronicCats/flipper-shields/assets/44976441/a9df70cf-4e2b-4cff-aea7-7a12318428c6)


### 2. Add the tracks to the template file. 
You must download the TestMagstripe.mag file from [Templates of Cards](https://github.com/zacharyweiss/magspoof_flipper/tree/main/assets) and substitute the tracks read.

![image](https://github.com/ElectronicCats/flipper-shields/assets/44976441/6f139191-5b1c-4eb6-9e92-fdc6e370a546)

