## Name
XcTree

## Description
XcTree is a simple and fast way to visualize complete datatypes.

## Attributes
* `xc-tree-datasource`: Attribute to pass data through

## Example Implementation

### HTML
```html
<xc-tree [xc-tree-datasource]="treeDataSource"></xc-tree>
```

### TypeScript
```js
treeDataSource: XcStructureTreeDataSource;
constructor(...) {
  this.treeDataSource = new XcStructureTreeDataSource(this.apiService, this.i18nService, environment.zeta.xo.runtimeContext, this.data);
}
```