## Fields

JSON is used to set the data displayed on the graph.

`names` (_array_) - names of the datasets

`x` (_array_) - array of arrays, each array consisting of two elements, the short name (displayed on the axis label) and the long name (displayed in the information panel)

`y` (_array_) - array of arrays, each array contains all of the y values for a dataset

## Example

```
{
    "names": ["Svalbard","Faro","Fort William"],
    "x":[["Mon", "Monday 18th"], ["Tue", "Tuesday 19th"], ["Wed", "Wednesday 20th"], ["Thu", "Thursday 21st"]],
    "y":[[1, 2, 2, 3], [23, 26, 25, 26], [13, 14, 20, 18]]
}
```