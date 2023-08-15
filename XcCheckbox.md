## Name
XcCheckbox

## Description
Wraps a basic HTML checkbox.

## Hints
If not explicitly set (via data-bound `checked` value or via click), the initial value is _indeterminate_, whose value is `null` in contrast to an unchecked checkbox, whose value is `false`.

To trigger a function each time, the checkbox' value changes, use the output `checkedChange` like `(checkedChange)="checkboxValueChange()"`

## Example Implementation
```html
<xc-checkbox
    label="Automatic Gearbox"
    [disabled]="!automaticGearboxAvailable"
    [(checked)]="automaticGearbox"
></xc-checkbox>
```
### Result
<img width="174" alt="checkbox" src="https://github.com/Xyna-Factory/xyna-zeta/assets/107180330/599ced8c-67f7-4660-9ab4-ff6e686a2f98">
