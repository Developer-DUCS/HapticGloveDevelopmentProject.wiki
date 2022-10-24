## **IMU Circuits**

## **Flex Circuits**
Flex circuits need a power point from the 5v source to power the board, as well as a ground for each sensor. Since the flex sensor is a resistor of its own, it doesn't need a resistor for power supply into the sensor, instead resistors should be used before sending the signal back to help the Arduino deal with the strain of power when flex sensor resistance is low. 

<img src="https://cdn.discordapp.com/attachments/918637218019553291/1031379918212317215/IMG_20221014_114032.jpg" alt="flexSensorCircuit1" width="200"/>
<img src="https://media.discordapp.net/attachments/1013809190562693212/1021575117177888788/unknown.png?width=196&height=22" alt="flexSensorCircuit2" width="200"/>

Above is the flex sensor circuit on a breadboard to show the wire configuration. Below is the values that the Arduino is able to read when the flex sensors are "straight" and when "bent" at ~90 degrees.

<img src="https://media.discordapp.net/attachments/1013809190562693212/1021575117177888788/unknown.png?width=196&height=22" alt="drawing" width="200"/>
<img src="https://media.discordapp.net/attachments/1013809190562693212/1021575117177888788/unknown.png?width=196&height=22" alt="drawing" width="200"/>



## Bluetooth Connection