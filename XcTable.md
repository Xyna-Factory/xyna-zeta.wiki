## Name
XcTable

## Description
A table that can be filled by a Workflow or locally. It can be configured to be selectable by user. The selection can be acquired through a selectionmodel.

![XcTable](https://github.com/user-attachments/assets/bd768329-91b5-41f2-8874-3fec62fad260)

## Attributes
* `xc-table-datasource`: Central attribute to bind the actual content of rows.
* `xc-table-allowsort`: enable sorting in header
* `xc-table-allowfilter`: enable filter field in header
* `xc-table-allowactivate`: allows the user to "activate" rows by double click
* `xc-table-allowselect`: allows the user to select rows
* `xc-table-multiselect`: allows the user to select multiple rows.

## Example Implementation
### HTML
```html
<xc-table [xc-table-datasource]="datasource" xc-table-allowsort xc-table-allowselect></xc-table>
```

### TypScript
```js
dataSource: XcRemoteTableDataSource<XoSomeDatatype>;
constructor(
...
) {
  ...
  this.dataSource = new XcRemoteTableDataSource(apiService, i18nService, RTC, 'xmcp.path.of.some.Workflow');
  this.dataSource.output = XoSomeDatatypeArray;
  const input = new XoWorkflowInput();
  this.dataSource.input = input;
}
```

## Tutorials
The component is also covered in the YouTube tutorial [Zeta Components walk-through](https://www.youtube.com/watch?v=uN1PlNAQwuo).