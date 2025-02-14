## Name
XcPlot

## Description
The component is used to show plots in a Zeta GUI, as illustrated in the following examples:

![Xc-plot-1 cropped](https://github.com/user-attachments/assets/5afcf5c7-e50e-45a7-ae7b-900b444105e7)
![Xc-plot-multi-ds-1](https://github.com/user-attachments/assets/fab657f4-edec-4430-b91d-30f5b77c0909)

## Attributes
* `To-do`: To-do

## Example Implementation
```html
<xc-plot
  [dataSourceContainer]="plotDataSourceContainer"
></xc-plot>
```

_plotDataSourceContainer_ is an array of _XcPlotDataSource_ (or a single instance of _XcPlotDataSource_, which is deprecated, see API).