
##   Problem Definition:

Design a wireless controlled robot to play piano of 37 keys and dimension of piano should be 43.44 * 17.4 * 5.6(in cms) so that it is compatible with robot. The robot should be audible and made up of light weight material. It is used for an upcoming event to entertain audience for 3 hours with its pleasant music within the range of 100 m radius. The additional features includes equilizer,Displaying welocme message and song name,keep ready next music in queue and it should rotate.The maximum cost should not exceed 2500 RS.



## List of Inputs and Outputs of robot 
|   Inputs   |   Outputs  | 
|------------|------------| 
|Electric Power|Music|
|Program Code|Controlled Output|
|LED|Equilizer| 

## Black Box representation of the model 
![](https://user-images.githubusercontent.com/47130704/52987018-93370d80-341f-11e9-86dc-bc60e80d3f7f.jpg) 

## List Of Functions of robot 
|Function|
|-------|
|Wireless control|
|Indicator|
|Equilizer|
|Display message|
|Playing music| 
|Movement of Slider|

## Functional Tree 
![](https://user-images.githubusercontent.com/47130704/52932407-983f8280-3375-11e9-99f8-098d73b6cec1.JPG) 


## Glass box representation of model in terms of requirements with respect to user actions 

![](https://user-images.githubusercontent.com/47130704/52932408-98d81900-3375-11e9-9fd0-217eadadf305.JPG) 

## Morphological Chart 
|Sl. no.|Function|Mean 1|Mean 2|Mean 3|Mean 4|
|-------|--------|------|------|------|------|
|1|Wireless|Bluetooth|Wi-Fi|GSM|IR remote|
|2|Display|LCD|QLED|Plasma|laptop|
|3|Equilizer|Bar|Waves|LED sequence|Parametric|
|4|Playing keys|Single fingered arm|Fishing Pole Rails|Five fingered arm|Mounted arm|
|5|Indicator|Buzzer|LED|Vibration|-|
|6|Movement of Slider|Free sliding wheel|Rack and pinion|Belt drive|Linkage mechanism|

## Selected Designs 

### Design 1 
![](https://user-images.githubusercontent.com/47130852/52946677-92a86380-339a-11e9-911b-06045a88a598.jpg) 

 * Five fingered
 * Rack and pinion 
 * Servo motor
 * LED Display

### Design 2 

![](https://user-images.githubusercontent.com/47130704/52988102-f62aa380-3423-11e9-8efd-c2c7ddae7ff7.jpeg) 
* Mounted Arm
* Servo motor
* IR Sensor
* Belt Drive
* LED Sequence Equilizer

### Design 3 

![](https://user-images.githubusercontent.com/47130852/52988365-ef506080-3424-11e9-813d-953f8b74136f.jpeg)

* Fish and Pole rails
* Linkage mechanism,Pin joint
* Servo Motor,DC Motor
* LCD Display

### Design 4

![](https://user-images.githubusercontent.com/47130852/52988364-eeb7ca00-3424-11e9-980a-940da2f8f4bb.jpeg)

* Fixed Arm
* DC motor,Gear
* Linkage Mechanism
* LCD Display

