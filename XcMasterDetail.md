## Name
XcMasterDetail

## Description
The component is used to show details for a selected entry in a side area. A common use case is displaying information about entries in a [XcTable](https://github.com/Xyna-Factory/xyna-zeta/wiki/XcTable).

## Hints
This component is meant for simple use cases. A more versatile alternative is the [XcStack](https://github.com/Xyna-Factory/xyna-zeta/wiki/XcStack). However, it's also somewhat more complex.

## Attributes
* `xc-master-detail-mode`
  * determines the master area's behaviour when the details are opened
  * allowed values: _side_ (default), _over_
  * _side_: the master area shrinks when the details are shown
  * _over_: the details overlap with the master area and the master area is locked while the details are shown
* `xc-master-detail-opened` boolean, controls whether the details are shown
* `xc-master-detail-position`
  * configures at which side of the master area the details are shown
  * allowed values: _start_, _end_ (default)
* `xc-master-detail-side-area-size`
  * sets the horizontal size of the detail area 
  * allowed values: _full_, _large_, _half_, _golden_ (default), _small_ (mentioned values sorted from large to small) 

# !!! TODO !!!

## Style
The class _xc-panel_ can be used to show to input fields in one row.
<img width="85" alt="button" src="https://github.com/Xyna-Factory/xyna-zeta/assets/107180330/feeff2eb-d779-4e85-8a73-b108c47f3201">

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
