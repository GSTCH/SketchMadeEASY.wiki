# Actuator ServoPWM
| Topic | Specification |
| :----- | :----- |
| Description | This class controls a position drive. Servo class PWM with frequency change of PWM. Only works with Arduino UNO R3 on Pin 9 and 10 but has no interrupt conflicts.<BR>**Sketch Made EASY** includes an auto map from input to actuator. The class map the range of the assigned input (via relation) to an angle.|
| Constructor | **ServoPwm(int Pin, int MinAngle, int MaxAngle)**<BR><u>Parameter</u><BR>`Pin:` Digital (Out) Pin with PWM 9 or 10 un Arduino UNO R3<BR>`MinAngle:`Minimum angle of the servo<BR>`MaxAngle:` Maximum angle of the servo | 
| Range | MinAngle…MaxAngle |
| Samples| ServoPwm* servo = new ServoPwm(9, 0, 180); |
| Examples |[Example 17‐Servo position in relation to a potentiometer]( https://github.com/GSTCH/SketchMadeEASY/wiki/Example-17%E2%80%90Servo-position-in-relation-to-a-potentiometer)  |
