# Actuator VariableOutput
| Topic | Specification |
| :----- | :----- |
| Description | Represent an analog output pin (PWM). Check board type to know the PINs able to make an [analog/PWM](https://www.arduino.cc/reference/en/language/functions/analog-io/analogwrite) signal.|
| Constructor | **DigitalOutput(int aPin)**<BR><u>Parameter</u><BR>`Pin:` PWM Pin number |
| Range | 0…255 |
| Samples| VariableOutput* led = new VariableOutput(5); |
| Examples | [02‐Dimming LED](https://github.com/GSTCH/SketchMadeEASY/wiki/Example-02%E2%80%90Dimming-LED)<BR>[03 ‐ Dimming LED with Switch](https://github.com/GSTCH/SketchMadeEASY/wiki/Example-03-%E2%80%90-Dimming-LED-with-Switch)<BR>[ 20‐Dependent input]( https://github.com/GSTCH/SketchMadeEASY/wiki/Example-20%E2%80%90Dependent-input)<BR>[ 21‐Alternate blink]( https://github.com/GSTCH/SketchMadeEASY/wiki/Example-21%E2%80%90Else-condition) |
