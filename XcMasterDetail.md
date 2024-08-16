## Name
XcMasterDetail

## Description
The component is used to show details for a selected entry in a side area. A common use case is displaying information about entries in a [XcTable](https://github.com/Xyna-Factory/xyna-zeta/wiki/XcTable).

## Hints
This component is meant for simple use cases. A more versatile alternative is the [XcStack](https://github.com/Xyna-Factory/xyna-zeta/wiki/XcStack). However, it's also somewhat more complex.

# !!! TODO !!!

## Attributes
* `xc-master-detail-mode`: Allowed values: _side_, _over_. _side_ leads to the master area to shrink when the details are shown, _over_ makes the details overlap with the master area and locks the master area while the details are shown. Default: _side_
* `xc-master-detail-opened`: Boolean-Flag, entscheidet, ob der Detail-Bereich angezeigt wird (default: false).
xc-master-detail-position: Werte start oder end konfigurieren, auf welcher Seite des Master-Bereichs der Detail-Bereich angezeigt wird (default: end).
xc-master-detail-side-area-size: Werte full, large, half, golden, small. Breite des Detail-Bereichs von groß nach klein (default: golden).
xc-master-detail-escapable: Boolean-Flag, entscheidet, ob der Detail-Bereich mit der Escape-Taste geschlossen werden kann. (default: false).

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
