## **IMU Circuits**

## **Flex Circuits**
Flex circuits need a power point from the 5v source to power the board, as well as a ground for each sensor. Since the flex sensor is a resistor of its own, it doesn't need a resistor for power supply into the sensor, instead resistors should be used before sending the signal back to help the Arduino deal with the strain of power when flex sensor resistance is low. 



Above is the flex sensor circuit on a breadboard to show the wire configuration. Below is the values that the Arduino is able to read when the flex sensors are "straight" and when "bent" at ~90 degrees.






## Bluetooth Connection