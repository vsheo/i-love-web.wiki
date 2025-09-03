# 03/09/2025
[Workshop live rendering](https://github.com/fdnd-task/your-tribe-for-life-squad-page/blob/main/docs/live-rendering.md)


## [directus filter links oefenen](https://github.com/fdnd-task/your-tribe-for-life-squad-page/blob/main/docs/live-rendering.md#directus-endpoint)
- https://fdnd.directus.app/items/person?fields=name&sort=name
- https://fdnd.directus.app/items/person?fields=name&filter={ "name": { "_starts_with": "D" }}
- https://fdnd.directus.app/items/person?fields=name&filter={ "name": { "_nstarts_with": "K" }}
- https://fdnd.directus.app/items/person?fields=name,birthdate&filter={ "birthdate": { "_lt": "01_01_2000" }}
- https://fdnd.directus.app/items/person?fields=name,birthdate&filter={ "birthdate": { "_between": ["01_01_2000", "01_01_2008"] }}
of
- https://fdnd.directus.app/items/person?fields=name,birthdate&filter={ "birthdate": { "_between": "01_01_2000,01_01_2008"}}
- 

7 kan niet omdat je niet in een array kan filteren