# RemoteControl AppInventor
| Topic | Specification |
| :----- | :----- |
| Description | This class represent a App built with MIT AppInventor. The functionality is compatible with FlySky FS-i6X. All channels are available as input.<BR><img src="https://github.com/GSTCH/SketchMadeEASY/blob/main/Resource/Images/GettingStarted/App_ScreenShot1.jpg" width="30%" height="30%"><img src="https://github.com/GSTCH/SketchMadeEASY/blob/main/Resource/Images/GettingStarted/App_ScreenShot2.jpg" width="30%" height="30%"><BR><ul><li>2 Joystick, each with two JoystickAxis</li><li>2 Potentiometer (VrA and VrB)</li><li>3 Switch with 2 Position (SwA, SwB, SwD)</li><li>1 Switch with 3 Position (SwC)</li></ul>|
| Constructor | <p>**AppInventor(EHardwareSerialMode HardwareSerialMode)**<BR><u>Parameter</u><BR>`HardwareSerialMode:` Works with HardwareSerial ([Link](https://www.arduino.cc/reference/en/language/functions/communication/serial/)). Choose one of enumeration:<ul><li>scHard</li><li>scHard1</li><li>scHard2</li><li>scHard3</li><ul></p> <p>**AppInventor(int RxPin, int TxPin)**<BR><u>Parameter</u><BR>`RX Pin:` SoftwareSerialMode, RX-Pin.<BR>`TX Pin:` SoftwareSerialMode TX-Pin<BR></p> |
| Range | JoystickAxis: -255 … 255<BR>VariableInput: 0…1023<BR>Switch2Position: 0…1<BR>Switch3Position: 0…2 |
| Samples| AppInventor\* remoteControl = new AppInventor(scHard1);
| Examples |[15-RemoteControl of a motor with an App](https://github.com/GSTCH/SketchMadeEASY/wiki/Example-15%E2%80%90RemoteControl-of-a-motor-with-an-App) | 
|Advanced | It’s possible to enable the remote control by condition. For this it existing a constructor with an additional condition parameter:<BR> **AppInventor(EHardwareSerialMode HardwareSerialMode, Condition\* ConditionWhenEnabled)** |
