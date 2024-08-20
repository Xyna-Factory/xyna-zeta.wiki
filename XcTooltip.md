## Name
XcTooltip

## Description
The XcTooltip directive can be used to show additional information (text, an image or an animation) when hovering over an element or focusing it via the tab key.

![Xc-tooltip](https://github.com/user-attachments/assets/ab7dcbac-f02c-44dd-8c46-5a3368a5afe4)

# !!! TODO !!!

## API
* `@Input('xc-tooltip') tooltip: string | TemplateRef<any>` text or html template to display
* ``
* ``
* ``
* ``
* ``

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

### TypeScript:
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