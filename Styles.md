## Variables

CSS variables are used to define styles for the graph. When any required styles are absent defaults will be provided, but to ensure that the graph fits in with the design of your page, and to reach the full potential of the graphene library, it is strongly advised that you set your own.

### Alphas

The alpha value to apply to colours used in the graph (_decimal_):

```
--alphas-background: 0.5;
--alphas-information-panel: 0.75;
--alphas-selection-box: 0.25;
--alphas-under-graph: 0.5;
--alphas-data-point: 0.25;
```

### Colours

The colour used to draw components of the graph (_hex colour_):

```
--colours-axes-labels: #EEEEEE;
--colours-background: #19283F;
--colours-highlight-indicator: #E0DEFF;
--colours-horizontal-lines: #555555;
--colours-information-heading: #FFFFFF;
--colours-information-panel: #333333;
--colours-information-sentences: #FFFFFF;
--colours-selection-box: #00FF00;
--colours-data-point-inner: #10EDD4;
--colours-data-point-outer: #10EDD4;

--colours-data-axis: #E0DEFF;
--colours-data-0: #FF0000;
--colours-data-1: #00FF00;
--colours-data-2: #0000FF;
--colours-data-3: #FFFF00;

--colours-data-stop-0: #FFFF00;
--colours-data-stop-1: #0000FF;
--colours-data-stop-2: #00FF00;
--colours-data-stop-3: #FF0000;
```

### Fonts

The font family, size and weight used to draw labels on the graph (_string_, _integer_, _identifier_):

```
--fonts-axes-labels-family: "Arial";
--fonts-axes-labels-size: 13;
--fonts-axes-labels-weight: normal;
--fonts-information-heading-family: "Arial";
--fonts-information-heading-size: 13;
--fonts-information-heading-weight: bold;
--fonts-information-sentences-family: "Arial";
--fonts-information-sentences-size: 13;
--fonts-information-sentences-weight: normal;
```

### Radii

The radius used to draw circles on the graph (_decimal_):

```
--radii-data-highlight-indicator: 4;
--radii-highlight-indicator: 2;
--radii-information-panel-border: 10;
--radii-data-point: 2;
```

### Widths

The stroke width used to draw lines on the graph (_decimal_):

```
--widths-data: 1.5;
--widths-data-highlight-indicator: 4;
--widths-highlight-indicator: 2;
--widths-data-point: 4;
```