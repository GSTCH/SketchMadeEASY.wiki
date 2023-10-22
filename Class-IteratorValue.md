# Input IteratorValue
| Topic | Specification |
| :----- | :----- |
| Description | Iterator steps by StepWidth between FromValue and ToValue. <BR>ECycleMode defines the kind and direction.<BR>StepTimeWidthMSec defines the duration of each step.<BR>Used e.g. to tests motors from MinSpeed to MaxSpeed, Servo between two angles, ....|
| Constructor | **IteratorValue(int FromValue, int ToValue, int StepWidth, int StepTimeWidthMSec, ECycleMode CycleMode)**<BR><u>Parameter</u><BR>`FromValue:` Start value<BR>`ToValue:`End value<BR>`StepWidth:` Optional with default 1. Step increment.<BR>`StepTimeWidthMSec:` Optional with default 50. Duration of each step in Milliseconds.<BR>`CycleMode`: Optional with default cmMin2Max_Min2Max (0). Defines the kind of the iteration.<BR>cmMin2Max_Min2Max (0): iterate from min to max e.g.: 1,2,3,4, 1,2,3,4, <BR>cmMin2Max2Min (1): iterate from min up max, down to min, up to max, … e.g. 1,2,3,4,3,2,1,2,3,4,3,2,1,…|
| Range | FromValue…ToValue |
| Samples| IteratorValue* iterator = new IteratorValue(0, 100);<BR>IteratorValue* iterator = new IteratorValue(0, 100, 5);<BR>IteratorValue* iterator = new IteratorValue(0, 100, 5, 1000);<BR>IteratorValue* iterator = new IteratorValue(0, 100, 10, 1000, cmMin2Max2Min);|
| Examples | [Test 31](https://github.com/GSTCH/SketchMadeEASY/blob/main/Arduino/Test/31-MotorI2C/31-MotorI2C.ino), [Test 50]( https://github.com/GSTCH/SketchMadeEASY/blob/main/Arduino/Test/50-ServoT1/50-ServoT1.ino), …|
