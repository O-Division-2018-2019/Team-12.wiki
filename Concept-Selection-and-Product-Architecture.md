## Below are the identified and prioritised **_objectives_** 
1. Quality of music 
2. Entertainment purpose
3. Ease of use
4. Affordable
5. Compatible
6. Durable 

## 1. Assign weightage for the stated objectives 
|Objectives|Weightage|
|----------|---------|
|Quality of music|9|
|Entertainment purpose|8|
|Ease of use|6|
| Affordable|5|
|Compatible|3|
|Durable |2| 


## 2.PUGH chart 
|Objectives|Weightage|Design idea 1|Design idea 2|Design idea 3|Design idea 4|
|----------|---------|-------------|-------------|-------------|-------------|
|Quality of music|9|+|+|DATUM|0|
|Entertainment purpose|8|--|-|DATUM|+|
|Ease of use|6|-|--|DATUM|0|
| Affordable|5|--|0|DATUM|--|
|Compatible|3|0|-|DATUM|-|
|Durable |2|++|0|DATUM|+|
|**+ SCORE**||11|09||12|
|**- SCORE**||32|23||13|
|**TOTAL**||-21|-14|0|-1|


## 3.Justifications 

|Design idea no.|Objective|Score given|Justification| 
|---------------|---------|-----------|------------| 
|1|Quality of music|+|As the robot has 10 fingers more number of tunes can be played.|
||Entertainment purpose|--|It don't have any extra functions like LED so it may fail to enteratian audience.|
||Ease of use|-|It has little bit complexity so user may face problems while playing.| 
||Affordable|--|Use of standard materials required|
||Compatible|0|As it has ten fingers it is compatible with piano size.|
||Durable|++|Fingers are made up of steel so it is more durable.|
|2|Quality of music|+|The robot can play both black and white keys|
||Entertainment purpose|+|As it is having equilizer it gives more entertainment|
||Ease of use|--|Bot with 5 fingers is difficult to use when compared to bot with 1 finger.|
||Affordable|-|It needs 5 motors and requires IR sensor.|
||Compatible|-|As it has 5 fingers it is compatible with piano comparitively.|
||Durable|0|Fingers are made up of wood there is chance of breaking.|
|3|Quality of music||
||Entertainment purpose||
||Ease of use||
||Affordable||
||Compatible||
||Durable||
|4|Quality of music|0|along with arms robot also moves,requires more time|
||Entertainment purpose|+|It has human like apperance|
||Ease of use|0|Manual buttons are used for interaction|
||Affordable|--|More Gears are used.|
||Compatible|-|Robot moves throughout keyboard| 
||Durable|+| Keys are more durable |

## 4. Selected Design is 3 


## 5. Clustering of sub-function and functions in to sub system in glass box/function tree.
 ![](https://user-images.githubusercontent.com/47130704/53096685-b825a080-3545-11e9-8622-7a18ad5e0627.jpg)  

## 6. Identified list of subsystems 
|Sl.no.|Sub system name|
|------|---------------|
|1|User Input|
|2|Notification|
|3|Play music|


## 8.System interaction details table(for all the subsystems)
 
  _Interaction details:_
  

  **Material interactions**: Solids, Liquids and gases that flow from one subsystem to next.
  
  **Energy interactions**: Energies that must be transmitted or shielded between subsystems.

  **Data interactions**: Signals (tactile, acoustic, electrical, visual, etc.) that must be processed from one sub system to the next.

  **Spatial interactions**: Geometrical dimensions, degrees of freedom, tolerances and constraints that must be maintained between the subsystems. 
   
                     User Input
  
|Interactions|Notification |Play Music |
|------------|-------------|------------|
|Energy interaction|Yes|Yes|
|Data interaction|Yes|Yes|
|Material interaction|No|No|
|Spatial interaction|Yes|Yes|


There is a energy interaction between user input and notification since there is a transmission of power.The given input is taken as a data and the output is given in the form of display.To play the music electrical energy is converted into sound energy.The given data is taken as the input to play the selected music.There is no material interaction between the user input and to play the music.All the sub systems are spatially interconnected.


  
                     Notification
    
|Interactions| User Input |Play Music |
|------------|-------------|-------------|
|Energy interaction|Yes|No|
|Data interaction|No|Yes|
|Material interaction|No|No|
|Spatial interaction|Yes|Yes|



There is a data interaction between notification and play music as LED turns on the music starts to play.There is electricity transfer between notification and input. There is no flow of materials. All the sub systems are spatially interconnected.



                      Play Music
 
|Interactions|User Input |Notification |
|------------|-------------|-------------|
|Energy interaction|No|Yes|
|Data interaction|Yes|Yes|
|Material interaction|No|No|
|Spatial interaction|Yes|Yes|


To notify user at the end of each music by displaying music energy interaction is required. To play next music and maintain equilizer data interaction is required.All the sub systems are spatially interconnected.








 
 
