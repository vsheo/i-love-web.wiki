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


## $state rune
$state is een rune in Svelte en geeft aan dat een variabele, zoals count, speciaal is en niet gewoon. Dit is een deel van Svelte-taal. in dit geval zorgt het ervoor dat de variable veranderd als er op de button geklikt wordt.

$state reageert hier met de reassignment van de count variable. als count veranderd dan veranderd het gelijk in de button

```svelte
<script>
	let count = $state(0);

	function increment() {
		count += 1;
	}
</script>

<button onclick={increment}>
	Clicked {count}
	{count === 1 ? 'time' : 'times'}
</button>
```

## $derived rune
```svelte
<script>
	let numbers = $state([1, 2, 3, 4]);
	let total = $derived(numbers.reduce((t, n) => t + n, 0));

	function addNumber() {
		numbers.push(numbers.length + 1);
	}
</script>

<p>{numbers.join(' + ')} = {total}</p>

<button onclick={addNumber}>
	Add a number
</button>
```
De expression binnen de $derived wordt opnieuw uitgevoerd elke keer wanneer de numbers waarden worden bijgewerkt.

## console log in svelte
dit kan met:
- `$state.snapshot(...)`
- `$inspect(...)`
beide laten hetzelfde zien
```svelte
<script>
	let numbers = $state([1, 2, 3, 4]);
	let total = $derived(numbers.reduce((t, n) => t + n, 0));

	function addNumber() {
		numbers.push(numbers.length + 1);
		console.log($state.snapshot(numbers));
	}
	$inspect(numbers);
</script>
```

## $effect rune
Svelte maakt zelf effects aan om de DOM bij te werken, maar je kunt ook zelf een effect maken met de $effect rune.
Dat moet je zo min als mogelijk doen. gebruik het meer als een ‘noodoplossing’. Vaak is een event handler een betere plek voor je side effects.

dit is een $effect die de teller sneller of langzamer laat gaan. dit lijkt op een functie
```svelte
<script>
	let elapsed = $state(0);
	let interval = $state(1000);

	$effect(() => {
		const id = setInterval(() => {
			elapsed += 1;
		}, interval);

		return () => {
			clearInterval(id);
		};
	});
</script>

<button onclick={() => interval /= 2}>speed up</button>
<button onclick={() => interval *= 2}>slow down</button>

<p>elapsed: {elapsed}</p>
```


## runes outside of components
als je een JS file hebt met de logica van je component. kan je hem importeren naar een andere file
```svelte
export const counter = $state({
	count: 0
});
```
dit mag geen `.js` file heten omdat we een rune hierin gebruiken. dus dan moeten wij het zo noemen `.svelte.js`
in dit geval `shared.svelte.js`

in je andere file kan je dit importeren en iets ermee doen:
```svelte
<script>
	import { counter } from './shared.svelte.js';
</script>

<button onclick={() => counter.count += 1}>
	clicks: {counter.count}
</button>
```
(file naam `counter.svelte`)

als je dit ergens wilt weer geven, kan je bijvoorbeeld je `app.svelte` file. hier hoef je dan alleen de counter te importeren
```svelte
<script>
	import Counter from './Counter.svelte';
</script>

<Counter />
<Counter />
<Counter />
```