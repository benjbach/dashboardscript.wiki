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
        "data": [..],
        "mode": "daily",
        "detail": dashboard.DETAIL_COMPACT,
        "conditions": [
            "Dose" == "Dose 1"', 
            "AgeBand" == "18 years and over"', 
            "Product" == "Total"'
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
