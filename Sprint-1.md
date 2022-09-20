
### Hand Movement And Part Measurement
|Movement| Movement Description| Sensor | Number Needed Per Hand |
|-----|-----|-----|-----|
|Hinge Finger Joint| The Bending of the fingers when opening and closing| Flex Sensor |5|
|Ball and Socket | The spreading of the fingers when open|???|???|
|Wrist Inflexion| The bending of the hand in 3-d space from vertical to horizontal with spin| IMU |1|
|Hand Positioning| How and where the hand sits in 3-d Virtual space| IMU |1|
|Hand Movement| Movement of the hand in comparison to the body| IMU & Arduino |1|

### Flex Sensor
The Flex sensor is a special Arduino sensor that measures the bending of an object through creating resistance that is read back by the Arduino. We have decided that the ZD10-100 500g Resistance Type FSR Sensor is the best for our project because it is readily available to us while also giving good and precise feedback for inputs. 

<img src="https://m.media-amazon.com/images/I/51NegauSKoL._AC_SL1001_.jpg" alt="drawing" width="30"/>

### IMU
The IMU or Inertial Mesurment Unit is a sensor that reads many things, but the three we are using it for this project are its Gyroscope, Accelerometer and it Magnetometer to help us find object location in 3-D space. We are using the HiLetgo GY-521 MPU-6050 MPU6050 for this project because it is small, affordable and most importantly has precise measurments to map out its own location with little to no error range. 

<img src="https://m.media-amazon.com/images/I/61Xr7VGOl1L._SL1010_.jpg" alt="drawing" width="120"/>