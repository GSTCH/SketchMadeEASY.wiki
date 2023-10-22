# Input FixValue
| Topic | Specification |
| :----- | :----- |
| Description | Represent a fix value<BR>**Sketch Made EASY** automatically scales the input to the actuators. The value range of the input is required for this. This range is given for most inputs. For FixValue the range can be defined by MinValue and MaxValue.|
| Constructor | **FixValue(int Constant)**<BR>**FixValue(int Constant, int MinValue, int MaxValue)**<BR><u>Parameter</u><BR>`Constant:` A fix value<BR>`MaxValue:` Lower limit of auto map<BR>`MinValue:` Upper limit of auto map |
| Range | Constant… Constant, MinValue…MaxValue |
| Const |FixValue::High()<BR>FixValue::Low()<BR>FixValue::On()<BR>FixValue::Off()<BR>FixValue::Percent(value) |
| Samples| FixValue speed = new FixValue(50);<BR>FixValue speed = new FixValue(50, 1, 100);|
| Examples | [01-Switch and Lamp](https://github.com/GSTCH/SketchMadeEASY/wiki/Example-01-%E2%80%90-Switch-and-Lamp)<BR>[03-Dimming LED with Switch](https://github.com/GSTCH/SketchMadeEASY/wiki/Example-03-%E2%80%90-Dimming-LED-with-Switch)<BR>[04-Blinking LED](https://github.com/GSTCH/SketchMadeEASY/wiki/Example-04-%E2%80%90-Blinking-LED)<BR>[05‐Motor fix speed, direction‐switch](https://github.com/GSTCH/SketchMadeEASY/wiki/Example-05-%E2%80%90-Motor-fix-speed,-On-Off%E2%80%90Switch)<BR>[06‐Motor variable speed, direction‐switch](https://github.com/GSTCH/SketchMadeEASY/wiki/Example-06%E2%80%90Motor-variable-speed,-On-Off%E2%80%90Switch)<BR>[07‐Motor variable speed, direction‐ and main‐switch](https://github.com/GSTCH/SketchMadeEASY/wiki/Example-07%E2%80%90Motor-variable-speed,-direction%E2%80%90-and-main%E2%80%90switch)<BR>[09‐Motor toggles between limit switches, main switch](https://github.com/GSTCH/SketchMadeEASY/wiki/Example-09%E2%80%90Motor-toggles-between-limit-switches,-main-switch)<BR>[10‐Main Motor turns between limit switches, second follows](https://github.com/GSTCH/SketchMadeEASY/wiki/Example-10%E2%80%90Main-Motor-turns-between-limit-switches,-second-follows)<BR>[11-Two motors, one turns after the other](https://github.com/GSTCH/SketchMadeEASY/wiki/Example-11%E2%80%90Two-motors,-one-turns-after-the-other)<BR>[16-EncoderMotor and LED controlled by FlySky-RemoteControl](https://github.com/GSTCH/SketchMadeEASY/wiki/Example-16%E2%80%90EncoderMotor-and-LED-controlled-by-FlySky-FS%E2%80%90i6X%E2%80%90RemoteControl)<BR>[20-Dependent input](https://github.com/GSTCH/SketchMadeEASY/wiki/Example-20%E2%80%90Dependent-input)<BR>[21-Else condition](https://github.com/GSTCH/SketchMadeEASY/wiki/Example-21%E2%80%90Else-condition)



|
