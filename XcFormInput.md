## Name
XcFormInput

## Description
Wraps a basic HTML input with some extra features like
* Inset icon to trigger special functions like clear content or show password
* Value-change observable
* Validation

### Result
<img width="283" alt="forminput" src="https://github.com/Xyna-Factory/xyna-zeta/assets/107180330/13923747-ac37-40d5-be83-18c8ac665feb">

## Hints
There is both a `disabled` and a `readonly` attribute. With both, the text won’t be editable while with the latter one set, the input can still get the keyboard focus.

## Example Implementation
```html
<xc-form-input
    label="Model"
    [(value)]="vehicleModel"
    [readonly]="!modelEditable"
    xc-form-validator-required
></xc-form-input>
```