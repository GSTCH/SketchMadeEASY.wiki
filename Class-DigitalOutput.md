# Actuator DigitalOutput
| Topic | Specification |
| :----- | :----- |
| Description | Represent a digital output pin. Used to turn objects on and off (e.g. LED, motor, relais, …).|
| Constructor | **DigitalOutput(int aPin)**<BR><u>Parameter</u><BR>`Pin:` Pin number|
| Range | 0…1 |
| Const  | `0:` DigitalInput::Low  \|  DigitalInput::Off  \|  DigitalInput::Pos0<BR>`1:` DigitalInput::High \|  DigitalInput::On  \|  DigitalInput::Pos1 |
| Samples| DigitalOutput* led = new DigitalOutput(6);|
| Examples |[01 ‐ Switch and Lamp](https://github.com/GSTCH/SketchMadeEASY/wiki/Example-01-%E2%80%90-Switch-and-Lamp)<BR>[04 ‐ Blinking LED](https://github.com/GSTCH/SketchMadeEASY/wiki/Example-04-%E2%80%90-Blinking-LED)<BR>[21-Alternate blink](https://github.com/GSTCH/SketchMadeEASY/wiki/Example-21%E2%80%90Else-condition) |
