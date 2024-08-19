## Name
XcFormLabel

## Description
An `XcFormLabel` is label to be used within forms.

<img width="492" alt="Labels" src="https://github.com/user-attachments/assets/1344a8d9-4992-4d47-ae21-d0c0da6cd9e0">

## Hints
This component can be used for standalone labels, as well as via an attribute in other form components, see example implementation.

## Style
Zeta bietet Attribut-Labels (s. Code-Beispiel) und alleinstehende Labels. Beide sind optisch nahezu identisch, was optische Einheitlichkeit gewährleistet, z.B. wenn nicht Framework-originäre Elemente in ein Formular eingebaut werden oder wenn das zu beschriftende Element ein *ngFor-Array enthält und das Label sich nicht mit wiederholen soll. Optisch sind separate Labels hauptsächlich dadurch von Attribut-Labels zu unterscheiden, dass beim Markieren des beschrifteten Elements kein Farbwechsel stattfindet.

## Example Implementation

### Standalone usage
```html
<xc-form-label>Firmware Images</xc-form-label>
```

### As an attribute in a form component
```html
<xc-form-input label="Name"></xc-form-input>
```