# Input DigitalInput

| Topic | Specification |
| :----- | :----- |
| Description | Represent a digital input pin (e.g. photoelectric barrier).<BR>The class [Switch2Position](https://github.com/GSTCH/SketchMadeEASY/wiki/Class-Switch2Position) knows in addition the parameter [SwitchResistoreMode](https://github.com/GSTCH/SketchMadeEASY/wiki/Switch-Resistore-Mode). |
| Constructor | **DigitalInput(int Pin, int DebounceTime)**<BR><u>Parameter</u><BR>`Pin:` Pin number<BR>`DebounceTime:` Optional with Default=50ms. The interval that must pass before a value changed is accepted. Duration in milliseconds. |
| Range | 0…1 |
| Const  | `0:` DigitalInput::Low  \|  DigitalInput::Off  \|  DigitalInput::Pos0<BR>`1:` DigitalInput::High \|  DigitalInput::On  \|  DigitalInput::Pos1 |
| Samples| DigitalInput*   digitalInput = new DigitalInput(5);<BR>DigitalInput*   digitalInput = new DigitalInput(5, 70); |
| Examples |  |
