
## [$props rune](https://svelte.dev/tutorial/svelte/declaring-props)
deze rune wordt gebruikt om data van de parent component mee te geven aan de children

dit werkt door een variable aan te maken met $props, en in een ander file een waarde te geven aan $props
file 1:
```svelte
<script>
	let { answer } = $props();
</script>

<p>The answer is {answer}</p>
```

file 2:
```svelte
<script>
	import Nested from './Nested.svelte';
</script>

<Nested answer={42} />
```


## [logic](https://svelte.dev/tutorial/svelte/if-blocks)
In svelte kan je ook if/else statement en loops maken
```svelte
{#if count > 10}
	<p>{count} is greater than 10</p>
{/if}
```


## [else](https://svelte.dev/tutorial/svelte/else-blocks)
```svelte
{#if count > 10}
	<p>{count} is greater than 10</p>
{:else}
	<p>{count} is between 0 and 10</p>
{/if}
```

## [else if](https://svelte.dev/tutorial/svelte/else-if-blocks)
```svelte
{#if count > 10}
	<p>{count} is greater than 10</p>
{:else if count < 5}
	<p>{count} is less than 5</p>
{:else}
	<p>{count} is between 5 and 10</p>
{/if}
```

## [each blocks](https://svelte.dev/tutorial/svelte/each-blocks)
Each blocks in svelte zijn loop, die gebruikt worden om over iet te itereren

```svelte
<div>
	{#each colors as color, i}
		<button
			style="background: {color}"
			aria-label={color}
			aria-current={selected === color}
			onclick={() => selected = color}
		>{i + 1}</button>
	{/each}
</div>
```

## [keyed each blocks](https://svelte.dev/tutorial/svelte/keyed-each-blocks)
ik kan deze niet uitleggen,... gebruik link


## [await](https://svelte.dev/tutorial/svelte/await-blocks)
await wordt in svelte ook gebruik als je op asynchronous data moet wachten.
zie voorbeeld in link





