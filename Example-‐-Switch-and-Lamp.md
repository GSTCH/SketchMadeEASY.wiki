# Example 01 - Sketch and Lamp
This document describe a simple example, turning a LED on and off by switch. To not use any resistors, the input is set to XYZ. This is the default value as well  

## Schematic
<img src="https://github.com/GSTCH/SketchMadeEASY/blob/main/Arduino/Example/01-SwitchAndLamp/01-SwitchAndLamp.jpg" width="50%" height="50%">  

## Code
#include <Easy.h>

#define SWITCHPIN 39  
#define LEDPIN 6   

void setup() {  
//***** Configure your sketch here...   
//((---- Initialize:   
//---- Create input:   

// A switch with two positions knows the value On and Off.   
$\color[RGB]{0,151,156}{ \text{Switch2Position* switchOnOff = new Switch2Position(SWITCHPIN);} } $  

//---- Create actuator:   
// A DigitalOutput knows the value On and Off.   
$\color[RGB]{0,151,156}{ \text{DigitalOutput* led = new DigitalOutput(LEDPIN);} } $  

//---- Define logic with conditions and relations   
// Define relation when switch is on   
$\color[RGB]{0,151,156}{ \text{CompareCondition* conditionSwitchOn = new CompareCondition(switchOnOff, OpEQ, Switch2Position::On);} } $  
$\color[RGB]{0,151,156}{ \text{Relation1to1* switchOnRelation = new Relation1to1(conditionSwitchOn, led, FixValue::On());} } $  

// Define relation when switch is off   
$\color[RGB]{0,151,156}{ \text{CompareCondition* conditionSwitchOff = new CompareCondition(switchOnOff, OpEQ, Switch2Position::Off);} } $  
$\color[RGB]{0,151,156}{ \text{Relation1to1* switchOffRelation = new Relation1to1(conditionSwitchOff, led, FixValue::Off());} } $  
//---))   

  // Initialize control  
  ControlManagerFactory::GetControlManager()->Setup();  
}  
  

void loop() {  
  // Run: No additional code is required  
  ControlManagerFactory::GetControlManager()->Loop();  
  
  // Depending on Arduino it needs a short delay. Do not add any other delays!  
  delay(5);  
}  

