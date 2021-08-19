* [Getting Started](getting-started)
* [Creating Layouts](layouts)
* [Creating widgets](widgets)
* [Complex Example](complex-example)

This section shows a simple example of how to script a dashboard. 

# Simple Example Example

![](https://github.com/rampvis/rampvis.github.io/blob/main/figures/dashboard-simple-example.png)

A dashboard is specified in a `json` file, commonly called `config.json`. Below is a very simple `config.json` that creates a dashboard with two time series.

```javascript
{  
    layout: ['mygroup'], 
    groups: [
        {
            id: 'myGroup',
            title: 'Two data streams',
            layout: ['data1', 'data2']
        }, 
    ],
    widgets: [
        {
            id: 'data1', 
            title: 'My data stream 1',
            dataField: 'Lothian',
            color: '#333',
            data: Data.from(options.data, Data.Fields.HEALTH_BOARD_ICU),
            visualization: 'linechart',
            mode: dashboard.MODE_CURRENT,
            detail: 'detailed',
            normalized: true
        },{
            id: 'data2',
            title: "My data stream 2",
            dataField: "Lothian",
            color: '#555',
            data: Data.from(options.data, Data.Fields.HEALTH_BOARD_HOSPITAL),
            visualization: 'linechart',
            detail: 'medium',
            mode: dashboard.MODE_CURRENT
        }
    ]
}
```

# Detailed Description

Let's go through this step by step. 

## Widgets

A dataset can be visualized by one or more widgets. A widget is a small chart of different size and that can show information in numbers, line charts, barcharts, maps, etc. The following example defines a widget for a data stream specified under the `data` attribute. Most of the attributes are self explaining. We need an 
* `id`, which is explained later
* a `title` that is shown above the widget, 
* a `dataField` which points to the attribute of the data (the json object in `data`) that is to be visualized), and a
* a [visualization](widgets#visualization). 

```javascript
{
   id: 'data1', 
   title: 'My data stream 1',
   dataField: 'Lothian',
   color: '#333',
   data: Data.from(options.data, Data.Fields.HEALTH_BOARD_ICU),
   visualization: 'linechart',
   mode: dashboard.MODE_CURRENT,
   detail: 'detailed'
},
```

To specify our data stream, this widget also should show full detail (`detail`), i.e., show detailed information about the data stream. There are two other options, `medium`, and `low` which are explained [here](widgets#detail).

Our second widget in the example above is very similar, but renders the chart with `medium` detail. You can see the differences in the screenshot above.

## Layouts and groups

Finally, we need to specify a layout for out two widgets. First, widgets need to be inside a group. Then, the groups defines the layout for its widgets.

```javascript
groups: [
   {
      id: 'myGroup',
      title: 'Two data streams',
      layout: ['data1', 'data2']
   }, 
],
````
The group again has an `id`, a `title` that is shown in the dashboard, and a `layout`. In the above case, both widgets, referenced by their `id`, are laid out vertically. 

To align them horizontally, nest them inside an array as in the following example.

```javascript
groups: [
   {
      id: 'myGroup',
      title: 'Two data streams',
      layout: [['data1', 'data2']]
   }, 
],
````

You can combine these two methods as described [here](layouts).

Eventually, all we need to do is to align groups using the same layout mechanism. In our example, we have only one group to layout.

```javascript
layout: ['mygroup'], 
```

 