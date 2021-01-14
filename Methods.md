## Classes

### GrapheneEngine

`addLinegraph(element, properties, data, axisFormatter, informationFormatter), addBargraph(element, properties, data, axisFormatter, informationFormatter)` - adds a line/bar graph to the engine that is positioned in _element_ with defined _properties_, displaying _data_, axis labels formatting (dependent on interval) handled by _axisFormatter_ and information label formatting handled by _informationFormatter_

>`axisFormatter(value, interval)` - value is the raw X value, interval is the distance between this label and the next one on the X axis, function should return a string to be displayed below the X axis
>
>`informationFormatter(value)` - value is the raw X value, function should return a string to be displayed on the information panel

`render` - draws all graphs that have been added to the engine but have not yet been drawn

`getGraph(element)` - retrieves a graph positioned in _element_

`removeGraph(element)` - removes a graph positioned in _element_

### GrapheneLinegraph

`updateData(data, properties)` - replaces _data_, replaces _properties_ (if supplied) and redraws the graph

`addHorizontalData(data, properties)` - adds data to each data set, replaces _properties_ (if supplied) and redraws the graph

#### Example data

```
{
    "x":["Mon", "Tue", "Wed", "Thu"],
    "y":[[23, 26, 25, 26], [13, 14, 20, 18]],
    "u":[[1, 2, 2, 3]]
}
```

`addVerticalData(data, properties)` - adds new data sets, replaces _properties_ (if supplied) and redraws the graph

#### Example data

```
{
    "names": ["Svalbard", "Faro", "Fort William"],
    "y":[[23, 26, 25, 26], [13, 14, 20, 18]],
    "u":[[1, 2, 2, 3]]
}
```