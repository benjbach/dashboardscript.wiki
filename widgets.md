# Creating Widgets

## Example 
```json
{
    "panels":[
     {
        "name": "vaccinated1",
        "title": "1st Dose Vaccination",
        "dataField": "NumberVaccinated",
        "type": "stats",
        "color": "#f00",
        "data": [{}{}{}],
        "mode": "daily",
        "detail": "compact",
        "conditions": [
            "'Dose' == 'Dose 1'", 
            "'AgeBand' == '18 years and over'", 
            "'Product' == 'Total'"
        ]
    }
    ]
}
```

## Reference

Fields with a start are 

| field | Description | Required | Default |
|-------|-------------|----------|---------|
| ``name`` | internal name of that widget | yes | |
| ``title`` | Title shown on top of widget | no | will not display any |
| ``dataField``| field name in each data element that should be displayed | yes | |
| ``color``| main color(s) for date in this widget | no | shades of grey |
| ``type``| {stats, geo, ... } | yes | |
| ``data``| a single object or an array of data objects | yes | |
| ``mode``| {daily, cumulative, } | yes | |
| ``detail``| {detailed, narrow, compact} | no | detailed | 
| ``conditions``| an array of expressions (as strings) used to filter objects from the data under ``data`` | yes | |

