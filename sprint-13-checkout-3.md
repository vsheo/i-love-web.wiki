# 03/09/2025
[Workshop live rendering](https://github.com/fdnd-task/your-tribe-for-life-squad-page/blob/main/docs/live-rendering.md)


## [directus filter links oefenen](https://github.com/fdnd-task/your-tribe-for-life-squad-page/blob/main/docs/live-rendering.md#directus-endpoint)
[documentatie 1](https://directus.io/docs/guides/connect/query-parameters)
[documentatie 2](https://directus.io/docs/guides/connect/filter-rules#available-operators)

- <p>https://fdnd.directus.app/items/person?fields=name&sort=name</p>
- <p>https://fdnd.directus.app/items/person?fields=name&filter={ "name": { "_starts_with": "D" }}</p>
- <p>https://fdnd.directus.app/items/person?fields=name&filter={ "name": { "_nstarts_with": "K" }}</p>
- <p>https://fdnd.directus.app/items/person?fields=name,birthdate&filter={ "birthdate": { "_lt": "01_01_2000" }}</p>
- <p>https://fdnd.directus.app/items/person?fields=name,birthdate&filter={ "birthdate": { "_between": ["01_01_2000", "01_01_2008"] }}</p>
of  
- <p>https://fdnd.directus.app/items/person?fields=name,birthdate&filter={ "birthdate": { "_between": "01_01_2000,01_01_2008"}}</p>
- <p>https://fdnd.directus.app/items/person?aggregate[count]=fav_tag&groupBy[]=fav_tag</p>

7 kan niet omdat je niet in een array kan filteren





## svelte code along v Dorien
- `npx sv create live-rendering`
door de interface gaan en kiezen wat je nodig hebt

- `cd live-rendering`

### data uit directus ophalen

in route map maakt je je routes map, maakt een nieuwe pagina aan op je site

om data op te halen moeten we een server bestant aan maken:
- `+page.server.js`
- en daarna met `$props()` data naar je page file te brengen

map maken die naar details pagina gaat
- `[id]`
omdat het gaat naar de detail pagina van die persoon met deze id, dit is een eigen code conventie









