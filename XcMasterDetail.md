## Name
XcMasterDetail

## Description
The component is used to show details for a selected entry in a side area. A common use case is displaying information about entries in a [XcTable](https://github.com/Xyna-Factory/xyna-zeta/wiki/XcTable).

<img width="1920" alt="Details" src="https://github.com/user-attachments/assets/6de97632-eb67-4c4a-b2a7-ba27f8fd6a28">

## Hints
This component is meant for simple use cases. A more versatile alternative is the [XcStack](https://github.com/Xyna-Factory/xyna-zeta/wiki/XcStack). However, it's also somewhat more complex.

## Attributes
* `xc-master-detail-mode`
  * determines the master area's behavior when the details are opened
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

## Usage
The html page needs an element `<xc-master-detail>` with two children (recommended type: `<xc-panel>`). One of them needs to have the attribute `master` and the other one `detail`, with each child containing the corresponding content to show.

The directive `[xc-master-detail-opened]` opens the details when `true` is passed.

## Example Implementation

### HTML
```html
<xc-master-detail [xc-master-detail-opened]="selectedCar">
  <xc-panel master>
    ...
  </xc-panel>
  <xc-panel detail>
    ...
  </xc-panel>
</xc-master-detail>
```

### TypeScript
```js
selectedCar = null;

constructor() {
  this.dsCars.localTableData = {...};
  this.dsCars.selectionModel.change.subscribe(this.tableSelectionChange.bind(this));
}

private tableSelectionChange(model) {
  this.selectedCar = model.selection[0] || null;
}
```

## Tutorials
The component is also covered in the YouTube tutorial [Zeta Components walk-through](https://www.youtube.com/watch?v=uN1PlNAQwuo).