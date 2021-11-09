## Layouts and groups

```json  
{
   "layout": 
   [
      [
         "summary",
         "vaccinations"
      ]
      ,"regions"
   ],
   "groups": 
   [
      {
          "name": "summary",
          "title": "Nation Summary",
          "layout": [["cases", "deaths","patients"]]
      }, 
      {
         "name": "vaccinations",
         "title": "Vaccinations",
         "layout": [["vaccinated1", "vaccinated2",["vaccinated3", "vaccinated4"]]]
      }, 
      {
         "name": "regions",
         "title": "NHS Boards",
         "layout": [
            [["regionsTestsNorm","covidInHospital","covidInICU"],
            ["covidDeaths","allDeaths"]]
         ]
       }
    ]
}
```


## Change Requests

- make groups and layout the same, i.e. not having 2 explicit levels but the same. 
- rename 'layout' to 'components'
- add attribute: 'pagination' to a group, with the following attributes: 
   * 'page' will render all components on the same page
   * 'tabs' will render each component in its own tab and the group has a set of tabs to chose from
