## Name
XcDefinitionProxy

## Description
Allows to combine predefined standard components in workflow and show them at a defined place.

## Attributes
* `xc-base-definition`: Pass defined components to Zeta. It can be build in workflow and direktly pass into this attribute. All Xo datatypes are in xmcp.forms.datatypes and deviate from xmcp.forms.datatypes.BaseDefinition.
* `xc-base-definition-data`: Data, that will be needed by defined components

## Definition Datatypes
* `BaseDefinition`
> * label shown label
> * dataPath Path to data, that will be needed to show the element. It searches in the Xo given by `xc-base-definition-data`.
> * hidden hides element
> * disabled deactivates element
> * hideIfEmpty If true it wille be hidden, if container has no subelements or string is empty or list behind dataPath is empty.
> * hideIfUndefined If true it will be hidden, if the element is undefined
> * style Whitespace seperated list of CSS classes
* `FormDefinition`
* `FormPanelDefinition`
* `TablePanelDefinition`
* `TreePanelDefinition`
* `TextItemDefinition`
* `TextInputDefinition`
* `DropdownDefinition`
* `PossibleValuesDefinition`
* `ButtonDefinition`
* `StartOrderButtonDefinition`
* `ComponentDefinition`
* `DefinitionListDefinition`

## Example Implementation
```html
<xc-definition-proxy
    [xc-base-definition]="definition"
    [xc-base-definition-data]="data"
></xc-definition-proxy>
```

```js

```