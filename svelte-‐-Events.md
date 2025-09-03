## [DOM events](https://svelte.dev/tutorial/svelte/dom-events)
met svelte kan naar elke DOM event luisteren

als de naam van de value hetzelfde is al de naam van de protery dan kan je het shorthand schrijven
```svelte
<div onpointermove={onpointermove}>
	The pointer is at {Math.round(m.x)} x {Math.round(m.y)}
</div>
```
```svelte
<div {onpointermove}>
	The pointer is at {Math.round(m.x)} x {Math.round(m.y)}
</div>
```

