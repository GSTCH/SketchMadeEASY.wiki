# Input UltrasonicRangefinder
| Topic | Specification |
| :----- | :----- |
| Description | A common Ultrasonic Rangefinders such as the HY-SRF05. Value (distance) in cm.<BR>**Sketch Made EASY** automatically scales the input to the actuators. The value range of the input is required for this. This range is given for most inputs. When measuring distances, these vary depending on the use. Therefore, the distance range can be defined by MinValue and MaxValue.|
| Constructor | **UltrasonicRangefinder(int EchoPin, int TriggerPin, int MeasureInterval)**<BR>**UltrasonicRangefinder(int EchoPin, int TriggerPin, int MeasureInterval, int MinValue, int MaxValue)**<BR><u>Parameter</u><BR>`EchoPin:` Digital (Input) Pin<BR>`TriggerPin:` Digital (Output) Pin<BR> `MeasureInterval:` Optional with default = 500 Milliseconds. Values less than 100 Milliseocond are capped to 100.<BR>`MinValue:` When not set, value is 0.<BR>`MaxValue`: When not set, value is 200cm.|
| Range | Parameter MinValue…MaxValue (default 0 …200) |
| Samples| UltrasonicRangefinder sensor = new UltrasonicRangefinder(6, 7, 800);<BR>UltrasonicRangefinder sensor = new UltrasonicRangefinder(6, 7, 800, 50, 100); |
| Examples | [19 ‐ Buzzer tone in relation to distance](https://github.com/GSTCH/SketchMadeEASY/wiki/Example-19-%E2%80%90-Buzzer-tone-in-relation-to-distance) |
