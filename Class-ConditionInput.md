# Input ConditionInput

| Topic | Specification |
| :----- | :----- |
| Description | Input combined with a condition. Depending on whether the condition is met or not, a different input is used. |
| Constructor | **ConditionInput(Condition\* Condition, Input\* TrueInput, Input\* FalseInput)**<BR><u>Parameter</u><BR>`Condition:` Condition selecting true or false input<BR>`TrueInput:` Input to use when condition is true<BR>`FalseInput:` Input to use when condition is false. |
| Range |  |
| Samples| Switch2Position* modeSelectionSwitch = new Switch2Position(6);<BR>FlySky* flySky = new FlySky(scHard2);<BR>AppInventor* app = new AppInventor(scHard3);<BR>CompareCondition* modeSwitch = new CompareCondition(modeSelectionSwitch, OpEQ, Switch2Position::Pos1);<BR>ConditionInput* motorSpeed = new ConditionInput(modeSwitch , flySky, app); |
| Examples |  |
