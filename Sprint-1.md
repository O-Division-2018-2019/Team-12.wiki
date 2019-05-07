# Sub System -
 User Input
# Fabrication Plan -
Acrylic linkages made from laser cutting  

 Foam sheet as base for Servo motor1
# Interaction aspect Details-
_Data Interaction_ - User given data is sent and recieved between bluetooth module and micro controller. 

 _Energy Interaction_ - Power is supplied to Bluetooth module and Servo motor1
# Program-
#include<Servo.h>  
Servo s1;  
char data=0; 

void setup() 

{ 

serial.begin(9600); 

 s1.attach(9); 

s1.write(80); 

delay(2000); 

}
 
void loop() 
 { 

  if(Serial.available() > 0)      // Send data only when you receive data: 

   { 

      data = Serial.read();        //Read the incoming data & store into data 

      Serial.print(data);          //Print Value inside data in Serial monitor 
    
  if(data=='1') 

  { 

    
  playKey(62); 

    playKey(60);
     playKey(43);
      playKey(60);
      playKey(34);
      playKey(54);
      delay(1000);
      playKey(62);
    playKey(60);
     playKey(43);
      playKey(60);
      playKey(30);
      playKey(50);
      delay(1000);
       playKey(62);
    playKey(60);
     playKey(22);
    playKey(44);
     playKey(50);
    playKey(54);
     playKey(60);
     delay(1000);
      playKey(19);
    playKey(19);
     playKey(40);
    playKey(48);
    playKey(30);
    playKey(48); 

  } 

    else if(data=='2') 

{     
   playKey(65); 

    playKey(65); 
     playKey(29);
      playKey(30);
      playKey(24);
      delay(100);
      playKey(24);
      playKey(43);
      delay(500);
       playKey(48);
        playKey(48);
        playKey(54);
        playKey(54);
        playKey(59);
        playKey(59);
        delay(100);
        playKey(63);
        delay(1000);
        
} 

} 

# Sub system Photo - 
![](https://user-images.githubusercontent.com/47130704/57214181-bd53a100-7006-11e9-845e-7d7a854ca667.jpeg) 

# Functionality Test Plan 
|Functions|Planned Inputs|Test Procedure|Expected Output|Pass/Fail| 
|---------|--------------|--------------|---------------|---------| 
|Bluetooth|Select and play music through bluetooth|using serial.data() and if else cases in program|if(data=='1'') play 1st music else play 2nd music|Pass|
|Servo1|make servo rotate from 0 to 110|using servo1.attach() and servo1.write()|servo is expected to rotate from 0 to 110|Pass| 


