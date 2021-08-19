* [Getting Started](getting-started)
* [Creating Layouts](layouts)
* [Creating widgets](widgets)
* [Complex Example](complex-example)

This section shows a simple example of how to script a dashboard. 

# Simple Example Example

A dashboard is specified in a `json` file, commonly called `config.json`. Below is a very simple `config.json` that creates a dashboard with two time series.

```javascript
{  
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

