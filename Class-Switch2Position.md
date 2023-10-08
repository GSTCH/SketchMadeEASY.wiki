# Switch2Position
| Topic | Specification |
| :----- | :----- |
| Description | Switch with two position (e.g. On/Off-Switch).<BR>Use one diginal in pin, set in the constructor. Optional is a debounce time (duration to ignore any changes after LOW/HIGH or HIGH/LOW change).<BR>This classes support the SwitchResistoreMode, set in the constructor. Default is internal pullup. |
| Constructor | **Switch2Position (int Pin, ESwitchResistoreMode SwitchResistoreMode, int DebounceTime)**<BR><u>Parameter</u><BR>`Pin:` Pin number<BR> `SwitchResistoreMode:` Details read [Switch-Resistore-Mode](https://github.com/GSTCH/SketchMadeEASY/wiki/Switch-Resistore-Mode-(PinMode)). Possible values are:<BR>* smPullDownInternal (=0)<BR>* smPullDownExternal (=1)<BR>* smPullUpExternal (=2)<BR>**Sketch Made Easy** hides the different values of the pin and always has the same value<BR>`DebounceTime:` Optional with Default=50ms. The interval that must pass before a value changed is accepted. Value in Milliseconds. |
| Range | 0 (Open), 1 (Close) |
| Const  | `0:` DigitalInput::Off    DigitalInput::Pos0<BR>`1:` DigitalInput::On    DigitalInput::Pos1 |
| Samples| Switch2Position* switch = new Switch2Position(5);<BR>Switch2Position* switch = new Switch2Position(5, smPullDownExternal);<BR>Switch2Position* switch = new Switch2Position(5, smPullUpExternal, 60);<BR> |
| Examples |  |