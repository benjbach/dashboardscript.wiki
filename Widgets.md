# Creating Widgets

## Example 

The below code shows a simple widget creating a detailed linechart with some conditions on the data.
```json
{
    "widgets":[
     {
        "id": "vaccinated1",
        "title": "1st Dose Vaccination",
        "dataField": "NumberVaccinated",
        "visualization": "linechart",
        "color": "#f00",
        "data": [{}{}{}],
        "cumulative": false,
        "timeUnit": "week",
        "detail": "detailed",
        "conditions": [
            "'Dose' == 'Dose 1'", 
            "'AgeBand' == '18 years and over'", 
            "'Product' == 'Total'"
        ]
    }
    ]
}
```

# Full reference 

## Widget parameters

| Field | Description | Required | Default | **Dev comments** |
|-------|-------------|----------|---------|------------------|
| ``name`` | internal name of that widget | yes | | |
| ``dataField``| field name in each data element that should be displayed | yes | | Could be combined with ``data`` into a data object with the actual values (single value, array of objects, array with values) and data field in case this is an array of objects? |
| ``data``| a single object or an array of data objects | yes |
 |  |
| ``mode``:warning:| {current, daily, cumulative, weekly, percent }. See [below](#mode). | yes | | Needs rethinking |
| ``conditions``| an array of expressions (as strings) used to filter objects from the data under ``data`` | yes | | |
| ``title`` | Title shown on top of widget | no | will not display any | |
| ``color``| main color(s) for date in this widget | no | shades of grey | |
| ``visualization``| {linechart, cargogram, barchart}. See [below](#Visualizations). | yes | | |
| ``detail``| ``high, medium, low``. See [below](#detail). | no | high | NOT IMPLEMENTED |
| ``layout``| {compact, vertical, horizontal}. See [below](#layout). | no| 'compact' | NOT IMPLEMENTED |
| ``trend`` ::warning:| see below | no | 'none' | NOT IMPLEMENETED | 
| ``min``:warning:| min value for the data shown  | no | '0' | NOT IMPLEMENETED (replacing ``mode``)| 
| ``max``:warning:| max value for the data shown| no | max found in data stream | NOT IMPLEMENETED (replacing ``mode``)| 
| ``timeUnit``:warning:| any sort of string | no | ``day'' | NOT IMPLEMENETED (replacing ``mode``)| 
| ``unit``:warning:| unit describing value | no | empty string | NOT IMPLEMENETED (replacing ``mode``)| 
| ``categories``| used to display categories in data vis, e.g., bars in horizontal ``barchart'' | no | nothing | | 
| ``cumulative``| whether a time series contains cumulative values or not | no | ``false'' | | 
| ``abbreviate``| abbreviates huge values in to ``k'' and ``M'' | no | ``false'' | | 

 	

### Fields for consideration

| Field | Description | Required | Default | **Dev comments** |
|-------|-------------|----------|---------|------------------|
| ``stats`` | Array of values this widget should show about the data: {mean, max, medium, min} | no | | How does this generalize to data other than time series? |

## Values 

### Visualizations

Type of visualizations.

| Flag | Data Input | Visualization(s) | **Dev comments**|
|------|------------|------------------|-----------------|
|``linechart``| Array of values, or array of objects (with definition of ``dataField`` field. | Depending on ``detail``, shows trendcharts, trend arrow, stats, etc..| rename to ``time series`` |
|``cartogram``| Array of objects with data value for a region | Cartogram | rename ``geo`` |
|``barchart``| Array of objects with at least two attributes. This visualization type also requires the `group` flag to indicate which data attribute are the bars. | Bar chart | rename ``barchart`` | 
|``gauge``| a single value with a min and max. | Some sort of progress bar or gauge | NOT IMPLEMENTED | 

### Detail 

* ``high``: Shows as much detail as possible around the data
* ``medium``: Provides a medium level of information
* ``low``: Shows the least information possible while making the widget as small as possible.  

### Layout

* ``horizontal`` will pack each widget into a horizontal layout
* ``vertical`` will pack each widget into a vertical layout
* ``compact`` balances the aspect-ratio of each widget.

### Trends
* ``timeWindow``: 7 // number of time steps in my time-array (i.e., last N time steps)
* ``timeLabel``: '1 week’ // >> “over the last X.