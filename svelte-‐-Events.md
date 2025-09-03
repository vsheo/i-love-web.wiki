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

## [inline handlers](https://svelte.dev/tutorial/svelte/inline-handlers)
je kan ook de functie in line schrijven ipv in een Script tag


## [Capturing](https://svelte.dev/tutorial/svelte/capturing)
ik begrijp niks van dit

## [Component events](https://svelte.dev/tutorial/svelte/component-events)
event handlers kan je door sturen net als $props

event handler is iets dat uitgevoerd wordt in response van een event. bijvoorbleed onclick, en dan gebeurt er iets.


## [Spreading events](https://svelte.dev/tutorial/svelte/spreading-events)

