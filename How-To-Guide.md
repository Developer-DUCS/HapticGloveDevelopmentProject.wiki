# Intro (Read me First)
This is the wiki page dedicated to the building your own haptic glove. If that is all you're interested in, then this is the only wiki page you will need to follow. Any changes you decide to make to your own system is entirely on you, with this acting only as a base haptic glove not designed for VR. You can easily adapt this glove to fit your own interests however. Have fun!

## Required parts
This is the list of parts, quantity and locations where the parts are available. This does not include tools, or fabric materials for the Glove
| Part Name | Quantity | Link |
| ---- | ---- | ---- |
| Arduino R3 Uno | 1 | [Arduino R3](https://www.amazon.com/Arduino-A000066-ARDUINO-UNO-R3/dp/B008GRTSV6/ref=sr_1_1_sspa?keywords=arduino+uno+r3&qid=1682965078&sprefix=arduino+uno+%2Caps%2C495&sr=8-1-spons&psc=1&smid=AA57DDZKZUZDL&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUExRTRSUzVINjJZVVNUJmVuY3J5cHRlZElkPUEwNTE4OTI2MjFWRVBNRVdEMjNVQiZlbmNyeXB0ZWRBZElkPUEwOTQ2MzM3TldERlZJRlBETEtRJndpZGdldE5hbWU9c3BfYXRmJmFjdGlvbj1jbGlja1JlZGlyZWN0JmRvTm90TG9nQ2xpY2s9dHJ1ZQ==) |
| Long Flex Sensor | 4 | [Long Flex Sensor](https://www.amazon.com/Adafruit-Long-Flex-sensor-ADA182/dp/B01BNNNS5Q/ref=sr_1_1?crid=35A1Z4NL2PMCS&keywords=long+flex+sensor&qid=1682965316&sprefix=long+flex+sensor%2Caps%2C153&sr=8-1) |
| Short Flex Sensor | 1 | [Small Flex Sensor](https://www.amazon.com/Electronic-Components-Sensor-Breadboard-Spacing/dp/B08B7N9784/ref=sr_1_1?crid=3UC3CMMU1W99W&keywords=short+flex+sensor&qid=1682965356&sprefix=short+flex+sensor%2Caps%2C169&sr=8-1) |
| IMU | 1 | [Inertial Measurement Unit](https://www.amazon.com/SunFounder-MPU6050-Raspberry-Gyroscope-Accelerator/dp/B0151GI5VI/ref=sr_1_21?crid=TRS9P5QK1LNO&keywords=IMU&qid=1682965377&sprefix=imu%2Caps%2C160&sr=8-21) |
| Multiplexer | 1 | [Multiplexer](https://www.amazon.com/HiLetgo-CD74HC4067-Channel-Multiplexer-Breakout/dp/B01DLHKLNE/ref=sr_1_1_sspa?crid=1M9LEILR3UNR5&keywords=multiplexer&qid=1682965425&sprefix=multiplexer%2Caps%2C131&sr=8-1-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUFMRkg4RTNBTVRHTkcmZW5jcnlwdGVkSWQ9QTA0NDUxMTk5TzFZTEZMOUlSNk8mZW5jcnlwdGVkQWRJZD1BMDAwMzI4NU9JNThCUkY0QkNSSCZ3aWRnZXROYW1lPXNwX2F0ZiZhY3Rpb249Y2xpY2tSZWRpcmVjdCZkb05vdExvZ0NsaWNrPXRydWU=) |
| Bluetooth Module | 1 | [HC-06](https://www.amazon.com/DSD-TECH-HC-06-Bluetooth-Raspberry/dp/B074J5WMH1/ref=sr_1_1_sspa?crid=1QQ4MVK05SG28&keywords=hc-06&qid=1682965470&sprefix=hc-06%2Caps%2C247&sr=8-1-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUFaU1hYVVFWTURFREcmZW5jcnlwdGVkSWQ9QTAzOTczMDMzRDU3SjZVOUFNNTJaJmVuY3J5cHRlZEFkSWQ9QTA3MDU5MDQxRU9XQlMwSEVNWTVBJndpZGdldE5hbWU9c3BfYXRmJmFjdGlvbj1jbGlja1JlZGlyZWN0JmRvTm90TG9nQ2xpY2s9dHJ1ZQ==) |
| 22 Gauge Wire | Enough | [22 Gauge](https://www.amazon.com/Fermerry-Stranded-Electric-Tinned-Copper/dp/B089CQHRDT/ref=sr_1_6?keywords=22%2Bgauge%2Bwire&qid=1682965486&sprefix=22%2Bga%2Caps%2C176&sr=8-6&th=1) |
| PCB Board | 1 | [PCB](https://www.amazon.com/ElectroCookie-Snappable-Arduino-Electronics-Gold-Plated/dp/B07ZYTZ48N/ref=sr_1_9?keywords=pcb+board&qid=1682965536&sprefix=PCB%2Caps%2C181&sr=8-9) |

## Soldering of Circuit

Here is the layout of the final circuit. This will need to be applied and soldered onto a pcb board. Use a simple breadboard to test, but values will not be read correctly until final circuit is soldered. 

![Circuit Design](https://cdn.discordapp.com/attachments/1013809479676088411/1092224307393998860/circuit.png)

## Download of code

On the main page of the GitHub, you will find "Final_Program_Code.ino". Download this and open with the Arduino IDE (This can be found at [https://www.arduino.cc/en/software](Here)). Upload the Code to the Arduino Uno R3.

## Testing of Circuit
To test this circuit, you can connect the Bluetooth module to the computer. You may need to guess what Com port the Bluetooth is connected to, but I found it usually connected to COM port 4 for serial monitors. Once the code is uploaded and the glove is wirelessly connected to the machine, you can read and test the values. During this process, you will need to change and map out the values read in the base code. You can do this by going into the code and changing the values read at 0 and 90 degrees. Change the corresponding values to the values read by a multimeter on your system. 


## Building of Glove
Finally, you will need to build and develop the glove to fit your prototype. This progress will require some work of your own, but I recommend finding a way to connect the PCB to the top of the Glove that way the Flex sensors can fit into finger inserts, and placement of the Arduino onto a wrist strap. 


With this, you should have the main tools and equipment needed to build a glove of your own! Experiment with different additions and addons to fit your specific needs! This project has no driver, so either you will need to build your own, find one that works or just use serial data. Best of Luck!

## Demo Video
[Video link to Vimeo](https://vimeo.com/manage/videos/824748438/97c0f6b8a6)