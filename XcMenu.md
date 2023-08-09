The `XcMenu` is a component to implement popup menus.

# Usage

## Create single instance
All `XcMenues` throughout your website share one single `XcMenu` instance. This instance should best be placed inside of the root component.
To control the `XcMenu`, the `XcMenuService` comes along with the `XcMenu`. To let the `XcMenuService` control the `XcMenu` component, you must link the service's `component`property to it:

### Example HTML
```
<xc-menu
    [xc-menu-items]="menuService.items"
    [xc-menu-with-arrow]="menuService.options.withArrow"
    [xc-menu-x-nextto-trigger]="menuService.options.xNexttoTrigger"
    [xc-menu-y-nextto-trigger]="menuService.options.yNexttoTrigger"
    [xc-menu-x-offset]="menuService.options.xOffset"
    [xc-menu-y-offset]="menuService.options.yOffset"
    [xc-menu-x-position]="menuService.options.xPosition"
    [xc-menu-y-position]="menuService.options.yPosition"
></xc-menu>
```

### Example TS
```
@ViewChild(XcMenuComponent)
set menu(value: XcMenuComponent) {
    this.menuService.component = value;
}
```

## Reference single instance
To reference this single instance for one of your menues inside the website, create a trigger element (e. g. a button) and link the menu to it.

### Example HTML
```
<xc-button
    *xc-menu-service="visible; let menuService"
    [xc-menu-trigger]="menuService.component"
    (xc-menu-trigger)="menuService.set(menuItems, {withArrow: true, xNexttoTrigger: true})"
    xc-i18n
>open-menu</xc-button>
```
*Hint: If you don't need a flag to switch visibility, just set `"true; let menuService"`*

### Example TS
```
class ... {
...
    menuItems: XcMenuItem[] = [{
        name: 'open in new tab',
        translate: true,
        click: () => console.log('opening in new tab')
    }, {
        name: 'delete',
        translate: true,
        click: () => console.log('deleting')
    }];
...
}
```