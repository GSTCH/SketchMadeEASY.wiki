# Actuator MotorStepperRotate
| Topic | Specification |
| :----- | :----- |
| Description | This class controls a stepper motor using [AccelStepper library](https://www.airspayce.com/mikem/arduino/AccelStepper/).|
| Constructor | **MotorStepperRotate(int Pin1, int Pin2, int Pin3, int Pin4, int Resolution, int GearRatio, EMotorInterfaceType MotorInterfaceType = miFull4Wire)**<BR><u>Parameter</u><BR>`Pin1:`Digital pin connected with motor shield<BR>`Pin2:`Digital pin connected with motor shield<BR>`Pin3:`Digital pin connected with motor shield<BR>`Pin4:`Digital pin connected with motor shield<BR>`Resolution:` Steps per revolution of the stepper motor (without gear)<BR>`GearRatio:` Gear box ratio<BR>`EMotorInterfaceType MotorInterfaceType:` Read AccelStepper documentation to get more informations. Optionally with value miFull4Wire. Possible values are:<BR><li>miFunction (=0)<BR><li>miDriver (=1)<BR><li>miFull2Wire (=2)<BR><li>miFull3Wire (=3)<BR><li>miFull4Wire (=4)<BR><li>miHalf3Wire (=6)<BR><li>miHalf4Wire (=8)<BR>| 
| Range | 0...255 |
| Samples| MotorStepperRotate* motor = new MotorStepperRotate(8, 10, 9, 11, 32, 64);<BR>MotorStepperRotate* motor = new MotorStepperRotate(8, 10, 9, 11, 32, 64, miFull4Wire );|
| Examples | Look test "37-MotorStepperRotate"|
