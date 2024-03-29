# Actuator MotorStepperRotateI2C
| Topic | Specification |
| :----- | :----- |
| Description | This class controls a stepper motor using [Adafruit Motor Shield Version 2](https://learn.adafruit.com/adafruit-motor-shield-v2-for-arduino/overview). This is able to control up to 2 stepper motors. It’s connected via I2C Bus. Up to 32 are stackable.<BR>|
| Constructor | **MotorStepperRotateI2C(int StepperNr, int Resolution, int GearRatio, int MaxCylcesPerSecond, EStepStyle StepStyle = ssSingle, int BusAdddress = 0x60)**<BR><u>Parameter</u><BR>`StepperNr:` stepper motor 1 or 2 of the shield<BR>`Resolution:` Steps per revolution of the stepper motor (without gear)<BR>`GearRatio:` Gear box ratio<BR>`MaxCylcesPerSecond:` Max frequency of the stepper motor [PPS]<BR>`StepStyle:` Type of stepper motor signal. Optionally with the value ssSingle. Possible values are:<BR><li>ssSingle (=1)<BR><li>ssDouble (=2)<BR><li>ssInterleave (=3)<BR><li>ssMicrostep (=4)<BR>`BusAdddress:` I2C Address of the shield. Optionally with the value 0x60. If several shields are stacked, the address must be changed (by soldering). If several shields are stacked, the address must be changed (by soldering).| 
| Range | 0...255 |
| Samples| MotorStepperRotateI2C* motor = new MotorStepperRotateI2C(2, 20, 71.1, 1000, ssSingle);|
| Examples |[13-Stepper motor with variable speed](https://github.com/GSTCH/SketchMadeEASY/wiki/Example-13%E2%80%90Stepper-motor-with-variable-speed)|
