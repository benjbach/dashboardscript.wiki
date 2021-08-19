* [Getting Started](getting-started)
* [Creating Layouts](layouts)
* [Creating widgets](widgets)
* [Complex Example](complex-example)

This section shows a simple example of how to script a dashboard. 

# Simple Example Example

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
   detail: 'detailed',
   normalized: true
},
```


