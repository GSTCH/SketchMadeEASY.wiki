# Actuator Servo360I2C
| Topic | Specification |
| :----- | :----- |
| Description | This class controls a rotation drive. It controls a continuously rotating servo using [Adafruit servo/PWM shield]( https://www.adafruit.com/product/1411#description) over I2C. Up to 62 are stackable.<BR>**Sketch Made EASY** includes an auto map from input to actuator. The class map the range of the assigned input (via relation) to a speed.|
| Constructor | **MotorServo360I2C(int ServoNr, int BusAddress)**<BR><u>Parameter</u><BR>`ServoNr:` Servo 0 to 15 of the shield<BR>`BusAddress:` Optionally with the value 0x40. This is the shield's default I2C address. If several shields are stacked, the address must be changed (by soldering).| 
| Range | 0…255 |
| Samples| Servo360I2C* servo = new Servo360ITC(1);<BR>Servo360I2C* servo = new Servo360ITC(1, 0x41) |
| Examples | [12-Servo360 controlled by a Joystick](https://github.com/GSTCH/SketchMadeEASY/wiki/Example-12%E2%80%90Servo360-controlled-by-a-Joystick) |
| Advanced  | Some servos don’t stop. They need an adjustment of the [pulse duration](https://en.wikipedia.org/wiki/Servo_control#:~:text=Generally%2C%20the%20minimal%20pulse%20will,will%20be%202%20ms%20wide.). For this it exist a constructor.<BR>**MotorServo360I2C(int ServoNr, int MaxForwardMillis, int StopMillis, int MaxBackwardMillis, int BusAddress)**<BR><u>Parameter</u><BR>`MaxForwardMillis: ` Default 2000ms<BR>`StopMillis:` Default 1500ms<BR>`MaxBackwardMillis:` Default 1000ms |
