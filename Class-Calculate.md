# Input Inverter
| Topic | Specification |
| :----- | :----- |
| Description | Tool class to make some simple mathematic calculations.|
| Constructor | **Calculate(Input\* Input1, Input\* Input2, EMathOperator Operator)** <BR><u>Parameter</u><BR>`Input1:`First term, any input class<BR>`Input2:`Second term, any input class<BR>`Operator:` Operator. Possible values are:<BR><li>OpPlus (1)<BR><li>OpMinus(2)<BR><li>OpDivideFloat(3)<BR><li>OpDivideInt(4)<BR><li>OpModulo(5)<BR><li>OpTimes(6)<BR>|
| Range | Depend on input |
| Samples| VariableInput\* sensorInput = new VariableInput(A1);<BR>Calculate\* substract100 = new Calculate(sensorInput, new FixValue(100), OpMinus); |
| Examples | |
