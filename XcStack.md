## Name
XcStack

## Description
XcStack allows to display elements in horizontally sliding panels.

## Attributes
* `xc-stack-items`: Objects containing the sliding panel components and some meta data
* `xc-stack-active`: activate and deactivate stack. Activation status can be aquired by activeChange observable.


## Example Implementation
```html
<xc-stack [xc-stack-items]="stackDataSource" [xc-stack-active]="active"></xc-stack>
```

```js
stackDataSource = new XcStackDataSource();
active: boolean

constructor(...) {
  const item = new XcStackItem();
  const itemData = new Xo...()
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
export class DynamicStackItemComponent extends XcStackItemComponent<DynamicStackItemComponentData> {
  ...
}
```