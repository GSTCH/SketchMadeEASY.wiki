# FixValue
| Topic | Specification |
| :----- | :----- |
| Description | Represent a fix value<BR>**Sketch Made EASY** automatically scales the input to the actuators. The value range of the input is required for this. This range is given for most inputs. For FixValue the range can be defined by MinValue and MaxValue.|
| Constructor | **FixValue(int Constant)**<BR>**FixValue(int Constant, int MinValue, int MaxValue)**<BR><u>Parameter</u><BR>`Constant:` A fix value<BR>`MaxValue:` Lower limit of auto map<BR>`MinValue:` Upper limit of auto map |
| Range | Constant… Constant, MinValue…MaxValue |
| Const |FixValue::High()<BR>FixValue::Low()<BR>FixValue::On()<BR>FixValue::Off()<BR>FixValue::Percent(value) |
| Samples| FixValue speed = new FixValue(50);<BR>FixValue speed = new FixValue(50, 1, 100);|
| Examples | |
