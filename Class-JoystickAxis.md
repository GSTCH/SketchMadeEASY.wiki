# Input JoystickAxis
| Topic | Specification |
| :----- | :----- |
| Description | Represent a joystichAxis. This is a variable (analog input) with auto calibration during startup. Value=0 is the centre position, value itself is +/-255.<BR>In the middle there is a dead zone where all changes are ignored<BR>To filter the smallest changes, there is the ConsideredMinChange parameter. Changes less than or equal to this value are suppressed. |
| Constructor | **JoyStickAxis (int AnalogPin, bool SwitchDirection, int DeadZoneWidth, int ConsideredMinChange)**<BR><u>Parameter</u><BR>`AnalogPin:` Analog Pin number <BR>`SwitchDirection:` Swap the sign<BR> `DeadZoneWidth:` Optional with default 20. Radius of a zone near the middle where the value is 0. Value in the resolution of the analog pin.<BR>` ConsideredMinChange:` Optional with default 5. The logic ignores changes less than or equal than this value. |
| Range | -255 … 255 |
| Samples| JoyStickAxis* joystickAxis= new JoyStickAxis(A0, true);<BR>JoyStickAxis* joystickAxis= new JoyStickAxis(A1, false, 10);<BR>JoyStickAxis* joystickAxis= new JoyStickAxis(A2, false, 10, 8); |
| Examples | [12‐Servo360 controlled by a Joystick](https://github.com/GSTCH/SketchMadeEASY/wiki/Example-12%E2%80%90Servo360-controlled-by-a-Joystick)<BR>[ 18 ‐ Stepper angle controlled by joystick](https://github.com/GSTCH/SketchMadeEASY/wiki/Example-18-%E2%80%90-Stepper-angle-controlled-by-joystick) |
