# Actuator Servo360PWM
| Topic | Specification |
| :----- | :----- |
| Description | This class controls a rotation drive. It controls a continuously rotating servo by changing the frequency of the PWM. Only works with Arduino UNO R3 on Pin 9 and 10 but has no interrupt conflicts.<BR>**Sketch Made EASY** includes an auto map from input to actuator. The class map the range of the assigned input (via relation) to a speed.|
| Constructor | **Servo360PWM(int Pin)**<BR><u>Parameter</u><BR>`Pin:` Digital (Out) Pin with PWM | 
| Range | 0…255 |
| Samples| Servo360PWM* servo = new Servo360PWM(9); |
| Examples |[Example 12‐Servo360 controlled by a Joystick](https://github.com/GSTCH/SketchMadeEASY/wiki/Example-12%E2%80%90Servo360-controlled-by-a-Joystick) |
| Advanced  | Some servos don’t stop. They need an adjustment of the [pulse duration](https://en.wikipedia.org/wiki/Servo_control#:~:text=Generally%2C%20the%20minimal%20pulse%20will,will%20be%202%20ms%20wide.). For this it exist a constructor.<BR>**MotorServo360PWM(int Pin, int MaxForwardMillis, int StopMillis, int MaxBackwardMillis)**<BR><u>Parameter</u><BR>`MaxForwardMillis: ` Default 2000ms<BR>`StopMillis:` Default 1500ms<BR>`MaxBackwardMillis:` Default 1000ms |
