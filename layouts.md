# Layouts

```json  
         layout: [
                [
                    'summary',
                    'vaccinations'
                ]
                ,'regions'
        ],
            groups: [
                {
                    name: 'summary',
                    title: 'Nation Summary',
                    layout: [['cases', 'deaths','patients']]
                }, 
                {
                    name: 'vaccinations',
                    title: 'Vaccinations',
                    layout: [['vaccinated1', 'vaccinated2',['vaccinated3', 'vaccinated4']]]
                }, 
                {
                    name: 'regions',
                    title: 'NHS Boards',
                    layout: [
                        [['regionsTestsNorm','covidInHospital','covidInICU'],
                        ['covidDeaths','allDeaths']]
                    ]
                }
            ],
```