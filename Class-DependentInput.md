# Input DependentInput

| Topic | Specification |
| :----- | :----- |
| Description | Tool class to assign different inputs to a relation. To do this, an input defines the index of the input to be used. This is usually a switch with 2 or 3 positions. |
| Constructor | **DependentInput(Input\* SelectionInput, Input\* InputValue1, Input\* InputValue2)**<BR>**DependentInput(Input\* SelectionInput, Input\* InputValue1, Input\* InputValue2, Input\* InputValue3)**<BR><u>Parameter</u><BR>`SelectionInput:` This input defines the index<BR>`InputValueX:` Used input when selection input hat value of X<BR><BR>**DependentInput(Input\* SelectionInput, Input\*\* InputValues, int aInputValuesCount)**<BR>`SelectionInput:` This input defines the index<BR>`InputValues:` Array of inputs. |
| Range |  |
| Samples| Switch3Position* modeSelectorSwitch = new Switch3Position(5, 6);<BR>DependentInput* dependentInput = new DependentInput(modeSelectorSwitch, FixValue::Off(), FixValue::Percent(50), new VariableInput(A0)); |
| Examples | [20-Dependent input](https://github.com/GSTCH/SketchMadeEASY/wiki/Example-20%E2%80%90Dependent-input) |
