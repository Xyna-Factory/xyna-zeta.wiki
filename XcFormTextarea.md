## Name
XcTextArea

## Description
This component provides a multi-line input field. It's a specialized version of an [XcFormInput](https://github.com/Xyna-Factory/xyna-zeta/wiki/XcFormInput) and can be used and configured in the same way.

## Result
![Textarea](https://github.com/user-attachments/assets/e8a7d456-d461-45ce-8c44-930cd57e9fbc)

## Hints
`disabled` and `readonly` can be applied. However, when set to `disabled` the field can't be focused and is skipped by screen readers, Hence, `readonly` is usually preferable.

## Attributes
* `xc-form-textarea-lines`
  * integer, sets the number of lines
  * default: _5_

## Example Implementation
```html
<xc-form-textarea label="Beschreibung" [(value)]="name" placeholder="Lorem Ipsum" ></xc-form-textarea>
```