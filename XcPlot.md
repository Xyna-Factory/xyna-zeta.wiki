## Name
XcPlot

## Description
The component is used to show plots in a Zeta GUI, as illustrated in the following examples:

![Xc-plot-1 cropped](https://github.com/user-attachments/assets/5afcf5c7-e50e-45a7-ae7b-900b444105e7)
![Xc-plot-multi-ds-1](https://github.com/user-attachments/assets/fab657f4-edec-4430-b91d-30f5b77c0909)

## Example Implementation
```html
<xc-plot
  [dataSourceContainer]="plotDataSourceContainer"
></xc-plot>
```

_plotDataSourceContainer_ is an array of _XcPlotDataSource_ (or a single instance of _XcPlotDataSource_, which is deprecated, see API).

## Hints
To-do
Die XcPlotComponent bezieht ihre Informationen aus der Property [dataSourceContainer] und die daran gebundenen XcPlotDataSource-Instanzen. Jedes Element in diesem Array repräsentiert dabei ein Plot, wobei das erste Element (also Index = 0) die dominante XcPlotDataSource ist.

Das bedeutet, dass jeder gezeigte Plot in der Komponente zwar seine Daten und sein Styling aus der jeweiligen XcPlotDataSource-Instanz bezieht, aber die Plot-Informationen (X/Y-Achsenbeschriftung, optimaler Zoomwert) bezieht sich nur auf die dominante Instanz.