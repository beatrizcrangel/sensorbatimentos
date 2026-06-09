#include <Wire.h> 
#include <LiquidCrystal_I2C.h> 
#include <PulseSensorPlayground.h> 

LiquidCrystal_I2C lcd(0x27, 16, 2); 

const int PinSensor = A0; 
PulseSensorPlayground pulseSensor; 

void setup() { 
  lcd.init(); 
  lcd.backlight();         
  lcd.print("Coloque o dedo"); 
  
  pulseSensor.analogInput(PinSensor);  
  pulseSensor.setThreshold(550); 
  
  pulseSensor.begin(); 
} 

void loop() { 
  int BPMatual = pulseSensor.getBeatsPerMinute(); 
  
  if (pulseSensor.sawStartOfBeat()) { 
    lcd.setCursor(0, 1);  
    lcd.print("Lendo..."); 
    delay(500);  
    lcd.clear(); 
    lcd.print("BPM: "); 
    lcd.print(BPMatual); 
  } 
  
  delay(20); 
}