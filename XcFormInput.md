## Name
XcFormInput

## Description
Wraps a basic HTML input with some extra features like
* Inset icon to trigger special functions like clear content or show password
* Value-change observable
* Validation
## Hints
There is both a disabled and a readonly attribute. With both, the text won’t be editable while with the latter one set, the input can still get the keyboard focus.

## Implementation
```html
<xc-form-input
    label="label-definition"
    [(value)]="injectedData.parameter.value"
    [readonly]="injectedData.readonly"
    xc-form-validator-required
></xc-form-input>
```