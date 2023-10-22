# Input Timer
| Topic | Specification |
| :----- | :----- |
| Description | Tool class with no real input. The value toggles between 0 and 1 in a defined time interval. |
| Constructor | **Timer(unsigned long IntervalMSec, bool StartHigh, int Times)**<BR><u>Parameter</u><BR>` IntervalMSec:` Interval of value change in Milliseconds<BR>` StartHigh:` Defines the value of the first interval.<BR>True: begins with high/1<BR>False: begins with low/0<BR>` Times:`Optional with default value -1.<BR><=0:  Endless<BR>>0: Only the defined amount times|
| Range | 0…1 |
| Const  | `0:` Timer::Low, Timer::Off<BR>`1:` Timer::High, Timer::On |
| Samples| Timer* timer = new Timer(1000, true);<BR>Timer* timer = new Timer(1000, false, 10); |
| Examples |[ Example 04‐Blinking LED]( https://github.com/GSTCH/SketchMadeEASY/wiki/Example-04-%E2%80%90-Blinking-LED)<BR>[ Example 21‐Alternate blink]( https://github.com/GSTCH/SketchMadeEASY/wiki/Example-21%E2%80%90Alternate-blink)  |
