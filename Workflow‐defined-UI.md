# Description
Define and orchestrate your website inside a Workflow. The `ZetaFramework` application contains a lot of *definition* data types (`xmcp.forms.datatypes`) which represent UI components. Use these to structure and to build up your UI. Transfering them to a Zeta website, they will be transformed into HTML components.
This way you can design an interactive website (nearly) without writing frontend code.

# Definitions
_For fields and their documentation look into the Xyna data types themselves._

## BaseDefinition
Base definition for all other definitions.




## Name
XcDefinitionProxy

## Description
Allows to combine predefined standard components in workflow and show them at a defined place.

## Attributes
* `xc-base-definition`: Pass defined components to Zeta. It can be build in workflow and direktly pass into this attribute. All Xo datatypes are in xmcp.forms.datatypes and deviate from xmcp.forms.datatypes.BaseDefinition.
* `xc-base-definition-data`: Data, that will be needed by defined components

## Definition Datatypes
* `BaseDefinition`
> * `label`: shown label
> * `dataPath`: Path to data, that will be needed to show the element. It searches in the Xo given by `xc-base-definition-data`.
> * `hidden`: hides element
> * `disabled` deactivates element
> * `hideIfEmpty`: If true it wille be hidden, if container has no subelements or string is empty or list behind dataPath is empty.
> * `hideIfUndefined`: If true it will be hidden, if the element is undefined.
> * `style`: Whitespace seperated list of CSS classes
* `FormDefinition` Container, that can include other definition components.
* `FormPanelDefinition` Deviate from FormDefinition, but generate XcPanel
> * `header`: Displays elements in header. Position can be defined by `Left Area` and `Right Area`.
> * `footer`: Same as Header for footer
* `TablePanelDefinition` Generate a table in a panel. It can be defined a tableinfo Workflow and a Workflow, that will be called if the user select a row.
> * `selectionDataPath` If user select a row and workflow for selection is defined, this attribute defines input for selection Workflow.
* `TreePanelDefinition` It shows a panel, that contains a tree of given datatype in datapath.
* `TextItemDefinition` Shows the value given by the datapath.
* `TextInputDefinition` Editable  TextItemDefinition.
* `DropdownDefinition` Creates Dropdown with a label. Pairs of Keys and values will be defined by PossibleValuesDefinition.
* `PossibleValuesDefinition` Defines a list for a DropdownDefinition.
* `StartOrderButtonDefinition` Defines a button, which will call a defined Workflow
* `ComponentDefinition` Reference to a component, which can be defined explicitly in typescript.
* `DefinitionListDefinition` with `DefinitionListEntryDefinition` Defines a definition list. Since a `<dl>` element is only allowed to have the children `<dt>` and `<dd>`, the `DefinitionListEntryDefinition` element will be unwrapped inside the html and thus aren't able to pass any style information (like the class `pre`). You can set the *Style* for the whole definition list, though. The `DefinitionListEntryDefinition` in turn can contain any other item definition like a `TextInputDefinition`.

## Example Implementation
```html
<xc-definition-proxy
    [xc-base-definition]="definition"
    [xc-base-definition-data]="data"
></xc-definition-proxy>
```

```js
definition: XoBaseDefinition;
data: XoText;

constructor(private readonly apiService: ApiService) {
  this.apiService.startOrder(
      this.rtc,
      'xmcp.wiki.DefineGUIPanel'
  ).subscribe(result => {
      if (result && !result.errorMessage && result.output && result.output.length > 1) {
        this.definition = result.output[0];
        this.data = result.output[1];        
      }
  });
}
```

### Workflow
<img alt="workflowDefinedUI" src="https://github.com/Xyna-Factory/xyna-zeta/assets/127193495/0d85cb14-fb17-44a2-ae96-534c6df0d602">

## Tutorials
Also see the YouTube tutorial [Workflow-defined UI](https://www.youtube.com/watch?v=JhT9iYLiplQ).