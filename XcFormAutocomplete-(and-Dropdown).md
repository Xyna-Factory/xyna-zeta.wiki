## Name
XcFormAutocomplete

## Description
A field with a value in it, where the value can be selected from a dropdown list. Dependent on how the `XcFormAutocomplete` is configured, it behaves like a typical dropdown field or like an input field with proposed values.

<img width="287" alt="autocomplete" src="https://github.com/Xyna-Factory/xyna-zeta/assets/107180330/18c792bd-ed33-45a9-939b-2bd33681b002">

## Attributes
* `xc-form-autocomplete-option`: Input and output to bind the currently selected value to
* `xc-form-autocomplete-options`: Array containing possible options
* `xc-form-autocomplete-asdropdown`: Autocomplete behaves like a dropdown (not possible to type text into the field)
* `xc-form-autocomplete-asinput`: Insert a text into the field that is not included in `options`

## Example Implementation

### HTML
```html
<xc-form-autocomplete
    label="Color"
    placeholder="choose color..."
    [(xc-form-autocomplete-option)]="color"
    [xc-form-autocomplete-options]="colors"
></xc-form-autocomplete>
```

### TypeScript
```js
color: string;
colors: XcOptionItem[] = [{
    name: 'white',
    value: '#eee'
}, {
    name: 'black',
    value: '#111'
}, {
    name: 'red',
    value: '#c32'
}];
```

