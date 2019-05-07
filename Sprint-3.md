# Sub System - 

Notification 

# Fabrication Plan - 

Acrylic box made from laser cutting 

Drilling holes and attaching hinges,nut-bolts 

Applying spray paint to make box aesthetically good 

# Interaction aspect Details - 
 _Data Interaction_ - Programmed characters are printed on LCD Display 

# Program - 
#include<Wire.h> 

#include<LiquidCrystal_I2C.h> 


LiquidCrystal_I2C lcd(0x27,16,2); 


void setup() 

{ 

  lcd.begin(); 

  lcd.clear(); 

  lcd.print("Twinkle Twinkle"); 

  Serial.begin(9600); 

} 


# Sub System Photo - 
![](https://user-images.githubusercontent.com/47130704/57215053-77e4a300-7009-11e9-9f87-8dd672a52e1d.jpeg) 
![](https://user-images.githubusercontent.com/47130704/57215051-76b37600-7009-11e9-9771-24fa7b3f0d31.jpeg) 

# Functionality Test Plan 
|Functions|Planned Inputs|Test Procedure|Expected Output|Pass/Fail| 
|---------|--------------|--------------|---------------|---------| 
|LCD module|integrate I2C with 1602A and print song name in LCD|using LCD.print() to print message in LCD|on LCD-"Twinkle Twinkle" message is displayed|Pass| 
|MIT App Inventor|Create an app to display song name and play Music|Test the app through bluetooth which is connected to AT2560|Play particular song and display song name when button is pressed in App|Pass|
