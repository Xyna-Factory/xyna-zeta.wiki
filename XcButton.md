## Name
XcButton

## Description
Wraps a basic HTML button with some extra features like
* a busy state
* aria compliance

## Hints
If you're looking for a button with an icon in it, see [XcIconButton](https://github.com/Xyna-Factory/xyna-zeta/wiki/XcIconButton)

## Example Implementation
```html
<xc-button
    (click)="apply()"
    [busy]="applying"
    [disabled]="applying"
>Apply</xc-button>
```
### Result
<img width="85" alt="button" src="https://github.com/Xyna-Factory/xyna-zeta/assets/107180330/feeff2eb-d779-4e85-8a73-b108c47f3201">
