# Goals
* Refresh Knowledge of Project since break
* Order Bluetooth Module, Multiplexer and Soldering Station
* Get Bluetooth Module Set up and tinker with Multiplexer

# Multiplexer
![Multiplexer Photo](https://cdn.discordapp.com/attachments/1013809190562693212/1074469978079760576/image.png)
## Uses
The purpose of multiplexers is to take multiple inputs and feed them through to a single Arduino Analog pin. This works as a clock signal of inputs are sent one after the other and given a special ID. These are usually 8x1 or 16x1 multiplexers, but we will only need a 2x1 multiplexer.
## Ours
Above is the HiLetgo CD74HC4067 CMOS Multiplexer Breakout Module. It allows up to 16 analog inputs to be made and read by a single port on the Arduino.
We plan to use this primarily to simplify the finger circuitry and allow us to use all fingers with only a slight delay. 
 ​
# Bluetooth
![Bluetooth Module Photo](https://cdn.discordapp.com/attachments/1013809190562693212/1074470109466345513/image.png)
## Uses
The HC-05 was able to send serial data at a 9600 baud rate. There are some momentary issues with switching it to our 115200 baud rate, but the HC-06 device is capable of switching over, up to 921600bps. This means all of our inputs will be able to be read over a distance without wired communication.
The HC-06 is also capable of connecting to any Bluetooth system and can be read as a simple COM Port to receive data. 
## Ours
This is the DSD TECH HC-06 Bluetooth 2.0 SPP module for Arduino. It can act as a master or slave device; however, it should only be needed as a master device, intended to send serial data over to a computer system to be interpreted. ​
# Unity
This time I have physics working.​The player can move around and interact with the balls, haven't been able to finish them picking up the ball and throwing it. Still Need to figure out how to emulate the glove with traditional keyboard and mouse inputs for throwing interaction. 