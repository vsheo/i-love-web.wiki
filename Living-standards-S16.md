# @function
- [first found it here](https://frontendmasters.com/blog/what-you-need-to-know-about-modern-css-2025-edition/#what-is-this)
- [@function MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@function#:~:text=The%20%40function%20CSS%20at%2Drule,)%20)%20within%20any%20property%20value.)


@function in CSS maakt het mogelijk om functies te definiëren binnen je stylesheet.  
Dit is handig wanneer je complexe berekeningen of lastig leesbare code hebt.  
Met een functie kun je die logica op een plek schrijven, waardoor je code eenvoudiger, overzichtelijker en beter onderhoudbaar wordt.  
Daarnaast voorkomt het herhaling en werk je volgens het DRY principe (Don’t Repeat Yourself).


Dit is de syntax:
```CSS
@function --function-name(<function-parameter>#?) {
  <declaration-rule-list>
}
```
- function-name mag je zelf bepalen
- parameters zijn variablen die je functie nodig heeft om te werken.
  - bijvoorbeeld je geeft een kleur mee, en de functie veranderd die kleur
- returns is wat uit de functie komt

en zo wordt je functie in code gebruikt:
```CSS
@function --transparent(--color, --alpha) {
	result: oklch(from var(--color) l c h / var(--alpha));
}

li:nth-of-type(1) {
	--base-color: #faa6ff;
	background-color: --transparent(var(--base-color), 0.8);
}
```

het is ook mogelijk om functies te nesten.
de geneste functie heeft toegang tot alle variables/custom properties in de 'parrent functie'

ik heb de voorbeeld van MDN kunnen gebruiken in een voorbeeld:
```CSS
@function --outer(--outer-arg) {
	--outer-local: 2;
	result: --inner();
}

@function --inner() returns <number> {
	result: calc(var(--outer-arg) + var(--outer-local));
}

li:nth-of-type(3) {
	background-color: oklch(from red --outer(1) c h);
}
```

De outer() functie neemt een waarde aan  
en geeft deze samen met een tweede waarde door aan inner().  
De inner() functie telt vervolgens deze twee waarden bij elkaar op.  
*Ik heb dit getest binnen een relative-color-functie om te controleren of het werkt.*


Ik ben hier kort mee bezig geweest, maar ik wil me er graag verder in verdiepen.  
Nu we veel in teams werken, lijkt het me heel handig om vaak gebruikte code, of moeilijke code in functies onder te schrijven, zodat de rest van het team die eenvoudig kan hergebruiken.  
Het is daarnaast verstandig om terug te kijken naar code die je zelf vaak gebruikt en die om te zetten naar functies.
Op die manier kun je jouw eigen code veel makkelijker opnieuw inzetten in andere projecten.
Zo kan je een soort eigen library maken van code die je zelf vaak gebruikt


*voor nu is het alleen in chrome en edge supported*