## Name
XcFormLabel

## Description
An `XcFormLabel` is label to be used within forms.

<img width="492" alt="Labels" src="https://github.com/user-attachments/assets/1344a8d9-4992-4d47-ae21-d0c0da6cd9e0">

## Hints
This component can be used for standalone labels, as well as via an attribute in other form components, see example implementation.

## Style
The standalone variant and the attribute variant are visually nearly identical. This helps to make the GUI look uniformly, e. g. when the element to be labeled is used within a *ngFor loop. However, standalone labels don't change color when being selected.

## Example Implementation

### Standalone usage
```html
<xc-form-label>Firmware Images</xc-form-label>
```

### As an attribute in a form component
```html
<xc-form-input label="Name"></xc-form-input>
```