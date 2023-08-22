## Name
XcStack

## Description
XcStack allows to display elements in horizontally sliding panels.

## Attributes
* `xc-stack-items`: Objects containing the sliding panel components and some meta data
* `xc-stack-active`: Active state of stack. Is passed to each stack item. Can be used to tell all stack items to halt expensive processes while inactive


## Example Implementation
```html
<xc-stack [xc-stack-items]="stackDataSource" [xc-stack-active]="active"></xc-stack>
```

```js
stackDataSource = new XcStackDataSource();
active: boolean

constructor(...) {
  const item = new XcStackItem();
  const itemData = new Xo...();
  ...
  item.setTemplate(new XcComponentTemplate(
      StackItemComponent,
      <StackItemComponentData>{ stackItem: item, data: itemData }
  ));
  this.stackDataSource.add(item);
}

export interface StackItemComponentData extends XcStackItemComponentData {
    data: Xo;
}