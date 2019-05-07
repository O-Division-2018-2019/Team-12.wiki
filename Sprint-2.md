# Sub System - 
Playing Music

# Fabrication Plan - 
 Acrylic linkage made from laser cutting 

 Nylon rod bent with heat gun  

 Aluminium rods drilled and grindened  

# Interaction aspect Details - 
 _Data Interaction_ -  data is sent and recieved between bluetooth module and micro controller. 

_Energy Interaction_ - Power is supplied to Servo2 by 5V adapter. 

_Spatial Interaction_ - The linkages of Servo1 and Servo2 are interconnected through washers,nuts and bolts. 

# Program - 

#include<Servo.h> 

Servo s2; 

void setup()  
{ 

serial begin(9600); 

 s2.attach(7); 

s2.write(60); 

delay(2000); 

} 

void playKey(int slidepos) 
   
{
 
s2.write(slidepos); 

delay(300); 

s1.write(81); 

delay(100); 
 
s1.write(65); 

delay(200); 

} 

# Sub system Photo - 
![](https://user-images.githubusercontent.com/47130704/57214933-13294880-7009-11e9-866c-6ca68f74439b.jpeg) 
![](https://user-images.githubusercontent.com/47130704/57214936-14f30c00-7009-11e9-92b7-d2245924bfc1.jpeg) 

# Functionality Test Plan 
|Functions|Planned Inputs|Test Procedure|Expected Output|Pass/Fail| 
|---------|--------------|--------------|---------------|---------| 
|Servo2|Servo should tap the piano key at particular angle given by servo1|provide angle by Servo2.attach() , servo2.write() and void playKey()|servo should rotate from 70 to 90|Pass| 
|Linkage mechanism|Servo2 should move horizontally according to angle of servo1|provide angle by |splayKey() and s1.write()|Servo2 should traverse from 0 to 110 along aluminium rod|Pass|
 

