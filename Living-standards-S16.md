# @function
- [Hier voor het eerst gezien](https://frontendmasters.com/blog/what-you-need-to-know-about-modern-css-2025-edition/#what-is-this)
- [@function op MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@function#:~:text=The%20%40function%20CSS%20at%2Drule,)%20)%20within%20any%20property%20value.)


Met `@function` kun je in CSS je eigen functies definiëren binnen je stylesheet.  
Dat is handig als je complexe berekeningen of slecht leesbare code hebt.  
Met een functie schrijf je die logica op één plek, waardoor je code eenvoudiger, overzichtelijker en beter onderhoudbaar wordt.  
Daarnaast voorkom je herhaling en werk je volgens het DRY-principe (Don't Repeat Yourself).


Dit is de syntax:
```CSS
@function --function-name(<function-parameter>#?) returns <type>? {
  <declaration-rule-list>
}
```
- De **functienaam** kies je zelf (hij begint altijd met `--`).
- **Parameters** zijn variabelen die je functie nodig heeft om te werken.
  - Je geeft bijvoorbeeld een kleur mee, en de functie past die kleur aan.
- **`returns`** (optioneel) geeft aan welk type waarde de functie teruggeeft.
- **`result`** is de waarde die uit de functie komt.

Zo gebruik je de functie in je code:
```CSS
@function --transparent(--color, --alpha) {
	result: oklch(from var(--color) l c h / var(--alpha));
}

li:nth-of-type(1) {
	--base-color: #faa6ff;
	background-color: --transparent(var(--base-color), 0.8);
}
```

Het is ook mogelijk om functies te nesten.  
De geneste functie heeft toegang tot alle variabelen (custom properties) van de 'parent'-functie.

Ik heb het voorbeeld van MDN gebruikt in een eigen voorbeeld:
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

De functie `--outer()` krijgt een waarde mee  
en geeft die, samen met een tweede waarde, door aan `--inner()`.  
De functie `--inner()` telt deze twee waarden vervolgens bij elkaar op.  
*Ik heb dit getest binnen een relative color-functie om te controleren of het werkt.*


Ik ben hier nog maar kort mee bezig geweest, maar ik wil me er graag verder in verdiepen.  
Omdat we veel in teams werken, lijkt het me heel handig om veelgebruikte of lastige code in functies onder te brengen, zodat de rest van het team die eenvoudig kan hergebruiken.  
Daarnaast is het verstandig om terug te kijken naar code die je zelf vaak gebruikt en die om te zetten naar functies.  
Zo kun je je eigen code veel makkelijker opnieuw inzetten in andere projecten,  
en bouw je eigenlijk een soort eigen library op van code die je vaak gebruikt.


*Op dit moment wordt `@function` alleen ondersteund in Chrome en Edge.*