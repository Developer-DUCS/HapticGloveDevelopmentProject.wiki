## **IMU Circuits**

## **Flex Circuits**
Flex circuits need a power point from the 5v source to power the board, as well as a ground for each sensor. Since the flex sensor is a resistor of its own, it doesn't need a resistor for power supply into the sensor, instead resistors should be used before sending the signal back to help the Arduino deal with the strain of power when flex sensor resistance is low. 

<img src="https://cdn.discordapp.com/attachments/918637218019553291/1031379918212317215/IMG_20221014_114032.jpg" alt="flexSensorCircuit1" width="300"/>
<img src="https://cdn.discordapp.com/attachments/918637218019553291/1031379918531080272/IMG_20221014_114024.jpg" alt="flexSensorCircuit2" width="300"/>

Above is the flex sensor circuit on a breadboard to show the wire configuration. Below is the values that the Arduino is able to read when the flex sensors are "straight" and when "bent" at ~90 degrees.  "Straight" values are not seen as perfect 0 degrees because of some natural back bend, and flex sensors were not perfectly measured all at 90 degrees when the values were captured for bent.

<img src="https://cdn.discordapp.com/attachments/918637218019553291/1034116663706132500/Straight_value.png" alt="straight" width="300"/>
<img src="https://cdn.discordapp.com/attachments/918637218019553291/1034116663181852743/Bent_Value.png" alt="bent" width="300"/>



## Bluetooth Connection