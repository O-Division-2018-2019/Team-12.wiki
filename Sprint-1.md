# Sub System -
 ### User Input
# Fabrication Plan -
### Acrylic linkages made from laser cutting
### Foam sheet as base for Servo motor1
# Interaction aspect Details-
### Data Interaction- User given data is sent and recieved between bluetooth module and micro controller
### Energy Interaction- Power is supplied to Bluetooth module and Servo motor1
# Program-
#include<Servo.h>  
Servo s1;  
char data=0; 
void setup() 
{ 
serial.begin(9600); 
 s1.attach(9); 
s1.write(80); 


