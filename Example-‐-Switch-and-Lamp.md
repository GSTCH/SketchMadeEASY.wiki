# Example 01 - Sketch and Lamp
This document describe a simple example, turning a LED on and off by switch. To not use any resistors, the input is set to XYZ. This is the default value as well

## Schematic
<img src="https://github.com/GSTCH/SketchMadeEASY/blob/main/Arduino/Example/01-SwitchAndLamp/01-SwitchAndLamp.jpg" width="50%" height="50%">  

## Code
#include <Easy.h>

//*****************************************************************<BR>
//* Configure your sketch here...<BR>
#define SWITCH_PIN 39<BR>
#define LED_PIN 6<BR>
<BR>
void setup() {
```diff
#  //((---- Initialize: 
#  //---- Create input:

#  // A switch with two positions knows the value On and Off.
+  Switch2Position* switchOnOff = new Switch2Position(SWITCH_PIN);

#  //---- Create actuator:
#  // A DigitalOutput knows the value On and Off.
+  DigitalOutput* led = new DigitalOutput(LED_PIN);

#  //---- Define logic with conditions and relations
#  // Define relation when switch is on
+  CompareCondition* conditionSwitchOn = new CompareCondition(switchOnOff, OpEQ, Switch2Position::On);
+  Relation1to1* switchOnRelation = new Relation1to1(conditionSwitchOn, led, FixValue::On());

#  // Define relation when switch is off
+  CompareCondition* conditionSwitchOff = new CompareCondition(switchOnOff, OpEQ, Switch2Position::Off);
+  Relation1to1* switchOffRelation = new Relation1to1(conditionSwitchOff, led, FixValue::Off());
#  //---))
```
  // Initialize control<BR>
  ControlManagerFactory::GetControlManager()->Setup();<BR>
}<BR>
<BR>
//*****************************************************************<BR>
//* Run: No additional code is required<BR>
void loop() {<BR>
  ControlManagerFactory::GetControlManager()->Loop();<BR>
<BR>
  // Depending on Arduino it needs a short delay. Do not add any other delays!<BR>
  delay(5);<BR>
}<BR>
