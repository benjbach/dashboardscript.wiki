```json
{
    "panels":[
                    name: 'vaccinated1',
                    title: '1st Dose Vaccination',
                    dataField: 'NumberVaccinated',
                    type: 'stats',
                    color: d3.color(COLOR_VACCINATON).brighter(.6),
                    data: Data.from(options.data, Data.Fields.COUNTRY_VACCINE_TOTAL),
                    mode: dashboard.MODE_DAILY,
                    conditions: [
                        'Dose == "Dose 1"', 
                        'AgeBand == "18 years and over"', 
                        'Product == "Total"'
                    ]
                }
]
}