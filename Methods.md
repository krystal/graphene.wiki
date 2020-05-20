## Classes

### GrapheneEngine

`addLinegraph(element, properties, data)` - adds a linegraph to the engine that is positioned in _element_ with defined _properties_, displaying _data_

`render` - draws all graphs that have been added to the engine but have not yet been drawn

`getGraph(element)` - retrieves a graph positioned in _element_

### GrapheneLinegraph

`updateData(data, properties)` - replaces _data_, replaces _properties_ (if supplied) and redraws the graph

`addHorizontalData(data, properties)` - adds data to each data set, replaces _properties_ (if supplied) and redraws the graph

#### Example data

```
{
    "x":[["Mon", "Monday 18th"], ["Tue", "Tuesday 19th"], ["Wed", "Wednesday 20th"], ["Thu", "Thursday 21st"]],
    "y":[[1, 2, 2, 3], [23, 26, 25, 26], [13, 14, 20, 18]]
}
```

`addVerticalData(data, properties)` - adds new data sets, replaces _properties_ (if supplied) and redraws the graph

#### Example data

```
{
    "names": ["Svalbard","Faro","Fort William"],
    "y":[[1, 2, 2, 3], [23, 26, 25, 26], [13, 14, 20, 18]]
}
```