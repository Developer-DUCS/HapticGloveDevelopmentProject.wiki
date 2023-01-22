# Sprint 6 (Bluetooth)

##  **Rp2040 Bluetooth**
The RP2040 Bluetooth system is a built in Bluetooth module. We originally planned on using this system to help transmit serial data wirelessly, but issues came up when it was found that the RP2040 low energy Bluetooth system can only send and receive Boolean data with another module. This makes this system unfit for our purposes

## **HC-05 Bluetooth**
The HC-05 Bluetooth module works against the RP2040's internal module system and because this module only works on boards with 8,16 or 20 MHz processors while the RP2040 uses a 133 MHz processor. 
This specific Module had a max baud rate of 57600 while our current system uses a baud rate of 115200, so this Module is also unfit.


# Hardware Demo
![Hardware Demo 1](https://cdn.discordapp.com/attachments/918637218019553291/1066832597549862952/image.png)
![Hardware Demo 2](https://cdn.discordapp.com/attachments/918637218019553291/1066833203446419536/image.png)
# Unity Demo
![Unity demo 1](https://cdn.discordapp.com/attachments/918637218019553291/1066832342318063679/image.png)
![Unity demo 2](https://cdn.discordapp.com/attachments/918637218019553291/1066832464632365076/image.png)

# Moving Forward
* Working on finishing Bluetooth system
* Soldering Circuit system
* Multiplexing Circuit
* Finishing Unity Sandbox Demo
* Configure computer to read serial data as hand motion
