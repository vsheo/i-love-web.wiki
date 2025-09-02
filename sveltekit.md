[sveltekit interactive tutorial](https://svelte.dev/tutorial/svelte/welcome-to-svelte)

wat zijn runes?
- 


## script tag
in svelte kan je JS variables aanmaken met de script tag
```JS
<script>
let name = bob;
</script>
```
name kan je daarna gebruiken in HTMl
```HTML
<h1>{name.uppercase()}</h1>
```

## CSS
in je component kan je CSS schrijven met de CSS tag
```CSS
<p>This is a paragraph.</p>

<style>
	p {
		color: orange;
		font-weight: bold;
	}
</style>
```
hier roepen we de p aan. als we dat ook doen in een ander component(p aanroepen voor styling) dan worden ze niet overschreven/ beinvloeden ze elkaar niet


als we een ander component willen toevoegen (nested component) dan kunnen we die eerst importeren met JS
```JS
<script>
	import Nested from './Nested.svelte';
</script>
```
en daarna plaatsen waar we die nodig hebbeb:
```HTML
<Nested />
```
als er in deze Nested.svelte file een p was met zijn eigen styling, dan veranderd dat niet als het geimporteerd wordt

## string met HTML opslaan
normaal als je een string maak dan wordt het opgeslagen al plain text. ook als hierin HTML elementen in staan.

als je de HTML werken wil hebben wanneer je de string gebruikt dan moet je eerst `@html` ervoor plaatsen
```svelte
<script>
	let string = `this string contains some <strong>HTML!!!</strong>`;
</script>

<p>{@html string}</p>
```




## state
$state:

