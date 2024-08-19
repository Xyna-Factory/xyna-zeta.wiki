## Name
XcMasterDetail

## Description
The component is used to show details for a selected entry in a side area. A common use case is displaying information about entries in a [XcTable](https://github.com/Xyna-Factory/xyna-zeta/wiki/XcTable).

<img width="1920" alt="Details" src="https://github.com/user-attachments/assets/6de97632-eb67-4c4a-b2a7-ba27f8fd6a28">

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

## Style
The class _xc-panel_ can be used to show to input fields in one row.

<img width="414" alt="Drawer" src="https://github.com/user-attachments/assets/89290fec-2b9d-4128-965c-772ffcfaa9a4">

# !!! TODO !!!

## Example Implementation
```html
<xc-button
    (click)="apply()"
    [busy]="applying"
    [disabled]="applying"
>Apply</xc-button>
```