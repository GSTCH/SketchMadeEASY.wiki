# CompareCondition
| Topic | Specification |
| :----- | :----- |
| Description | **Sketch Made EASY** combines inputs with actuators through logic. The logic is defined by the conditions. If a condition is true, the relation to the actuator is active. This condition compares the value of an input with a parameter value.|
| Constructor | **CompareCondition(Input\* Input, ECompareOperator CompareOperator, int CompareParameter)**<BR><u>Parameter</u><BR>`Input:` Any input whose value should be compared.<BR>`CompareOperator:` Operator<BR>* OpEQ (1): Equals =<BR>* OpGT (2): Greater than ><BR>* OpLT (3): Less than <<BR>* OpNEQ (4): Not equal to !=<BR>* OpGTE (5): greater than or equal to >=<BR>* OpLTE (6): less than or equal to <=<BR> `CompareParameter:` Value to compare with|
| Samples| CompareCondition* motorStopCondition = new CompareCondition(mainSwitch, OpEQ, Switch2Position::Off);|
| Examples | |
