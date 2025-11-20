# Generate a color palette with CSS
In deze blog zal ik uitleggen hoe ik CSS color function, [color()](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/color_value/color)en ralative values gebruik om een color pallete te genereren


## Wat is color function en wat kan je ermee?
[uit dit artikel](https://ishadeed.com/article/css-relative-colors/#hsl-colors) heb ik geleerd hoe je color function kan gebruiken om kleuren te veranderen.  
wat het doet is, het neemt een kleur, op die kleur kan je de individuele waarden aanpassen.  
voor hsl color function ziet de syntax er zo ui:  
```CSS
hsl(from 'origin-color' h s l)
```  
als je h s l uit schrijft dan blijven de waarde hetzelfde, als je het vervangt met een getal dan veranderd alleen die waarde naar het nieuw getal
bijvoorbeeld, hier  verander ik de hue waardoor mn kleur veranderd:  
```CSS
background-color: hsl(from #9333ea 20 s l);
```  
als je lichtere of donkere versie van dezelfde kleur wilt maken dan hoef je de lightness waarde aanpassen:  
```CSS
/* Darker */
background-color: hsl(from #9333ea h s calc(l - 20));
/* Lighter*/
background-color: hsl(from #9333ea h s calc(l + 20));
```
Hier heb ik calc gebruikt om te berekenen hoeveel donkerder en lighter de l waarde koet worden.  
1 = is was het was en daarop tellen we op of af voor lichter en donkerder.  

mischien heb je al opgemerkt, maar we geven nu een hex color code mee, en veranderen de lightness waarde.
Hoe kan dat?  
de hsl() color function zet zelf de kleur om naar hsl en veranderd daarna de l waarde

Dit werkt ook voor kleuren in andere formaten
```CSS
/* hsl */
background-color: hsl(from hsl(201, 72%, 18%) h s calc(l + 20));
/* oklch */
background-color: hsl(from oklch(69.58% 0.16 55.54) h s calc(l + 20));
```

dit kunnen we doen met hsl() maar ook met [oklch()](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/color_value/oklch), voorbeeld:  
```CSS
background-color: oklch(from #9333ea calc(l + 20) c h);
```  

*bij hsl is in de browser srgb als je over de kleur hovert, maar bij oklch staat er wel oklch*  
<img width="504" height="105" alt="image" src="https://github.com/user-attachments/assets/d784ec2e-140b-4143-94b7-8fda0416d027" />  
<img width="504" height="105" alt="image" src="https://github.com/user-attachments/assets/484fd54c-fedd-494d-abeb-198604dd536c" />

oklch heeft meer waardes tussen de kleuren waardoor de lichtere en donkere variaties mooier eruit zien omdat ze niet te vel of donker worden.  
in deze blog/tutorial zal ik verder gaan met oklch.


## Custom properties
om in een project overal de color function uit te schreven is veel schrijf werk, en moeilijk te onderhouden.
met custom properties kunnen we dat makkelijker maken.
bijvoorbeeld:  
```CSS
:root {
    --primary: oklch(32.79% 0.063 237.53);
    --primary-light: oklch(from var(--primary) calc(l + 0.1) c h);
}

div {
  background-color: var(--primary-light);
```  
<img width="791" height="155" alt="image" src="https://github.com/user-attachments/assets/2545aaea-3cc6-47fe-95ce-492d92576d61" />


op deze schrijf wijze kan je veel makkelijker de kleuren gebruiken, en als je de --primary kleur veranderd, dan veranderen alle kleur variaties.


## Don't repeat yourself
Als we dit gebruiken dan komt er veel herhling voor, dat zie je pas als je meer kleuren/ kleuren variaties gaat toevoegen:  
```CSS
:root {
	--primary: oklch(32.79% 0.063 237.53);
	--secondary: oklch(0.6073 0.1939 31.79);
	--neutral: oklch(0.7 0.2358 326.14);

	--primary-dark-2: oklch(from var(--primary) calc(l - 0.1) c h);
	--primary-dark-1: oklch(from var(--primary) calc(l - 0.05) c h);
	--primary-light-1: oklch(from var(--primary) calc(l + 0.1) c h);
	--primary-light-2: oklch(from var(--primary) calc(l + 0.2) c h);

	--secondary-dark-2: oklch(from var(--secondary) calc(l - 0.1) c h);
	--secondary-dark-1: oklch(from var(--secondary) calc(l - 0.05) c h);
	--secondary-light-1: oklch(from var(--secondary) calc(l + 0.1) c h);
	--secondary-light-2: oklch(from var(--secondary) calc(l + 0.2) c h);

	--neutral-dark-2: oklch(from var(--neutral) calc(l - 0.1) c h);
	--neutral-dark-1: oklch(from var(--neutral) calc(l - 0.05) c h);
	--neutral-light-1: oklch(from var(--neutral) calc(l + 0.1) c h);
	--neutral-light-2: oklch(from var(--neutral) calc(l + 0.2) c h);
}
```  
<img width="791" height="400" alt="image" src="https://github.com/user-attachments/assets/4bfac85e-1aaf-4a41-97e5-6d9052e0f22a" />


Gelukkig is er met puur CSS een oplosssing hiervoor:  
```CSS
:root {
	--primary: oklch(32.79% 0.063 237.53);
	--secondary: oklch(0.6073 0.1939 31.79);
	--neutral: oklch(0.7 0.2358 326.14);
}

.primary,
.secondary,
.neutral {
	--dark-2: oklch(from var(--color) calc(l - 0.1) c h);
	--dark-1: oklch(from var(--color) calc(l - 0.05) c h);
	--light-1: oklch(from var(--color) calc(l + 0.1) c h);
	--light-2: oklch(from var(--color) calc(l + 0.2) c h);
}

.primary {
	--color: var(--primary);
}

.secondary {
	--color: var(--secondary);
}

.neutral {
	--color: var(--neutral);
}
```
```HTML
<ul class="primary">
	<li>
		<h2>Primary</h2>
	</li>
	<li>
		<div></div>
	</li>
	<li>
		<div></div>
	</li>
	<li>
		<div></div>
	</li>
	<li>
		<div></div>
	</li>
	<li>
		<div></div>
	</li>
</ul>
```  
Dit lijkt in de browser precies hetzelfde als de vorige, maar in code zijn er 3 nadelen:
- je moet nu in HTML een class toevoegen
- en de kleur variaties voor alle kleuren zullen allemaal `--dark-2`, `--dark-1`, `--light-1`, `--light-2` zijn, de class in HTML bepaald de kleur die getoont wordt.
- omdat de classes, voor de variaties, allemaal dezelfde namen heben, kan je maar 1 toevoegen per container.
  - dus aan je container geef je `primary` mee, dan kan je in die container alle variaties van `primary` gebruiken, en de hoofd kleuren: `--primary`, `--secondairy`, `--neutral`.
  - als je in je container een element een nieuw class geeft dan kan je op die container en alles daarin wel de kleur variaties van een ander gebruiken
```HTML
<ul class="primary">
	<li>
		<h2>Primary</h2>
	</li>
	<li>
		<div></div>
	</li>
	<li class="secondary">
		<div></div>
	</li>
</ul>
```

## Oplossing
de die ik heb gevonden was SCCS, hier kan je een loop maken om alle kleur varianten te maken. elke kleur krijgt zijn eigen custom property, waardoor je niet Met classes hoeft te werken.  
voorbeeld:  
```SCSS
// Original colors
$colors: (
	primary: oklch(32.79% 0.063 237.53),
	secondary: oklch(0.6073 0.1939 31.79),
	neutral: oklch(0.7 0.2358 326.14)
);

// lighter and darker variants
$variants: (
	dark-2: -0.1,
	dark-1: -0.05,
	light-1: 0.1,
	light-2: 0.2
);

// make custom properties for each color variant
:root {
	// Take each color in $colors and separate the name and the color code
	@each $color-name, $color-value in $colors {
		// use name and color code to make a CSS custom property
		--#{$color-name}: #{$color-value};

		@each $variant-name, $offset in $variants {
			//  use name + variant name to make a new custom property
			// And use color code + variant in color function
			--#{$color-name}-#{$variant-name}: oklch(from var(--#{$color-name}) calc(l + #{$offset}) c h);
		}
	}
}
```

* Framework: ik heb gebropeerd deze loop na te maken in Vuie en Svelte, maar helaas is het nit mogelijk om in die files over CSS te loopen *

## Progressive Enhanced
### hsl & oklch
oklch wordt sinds 2023 ondersteund in de meest gebruikte browsers, chrome, edge, safari en opera. sinds 2025 wordt het ook in safari, samsung internet ondersteund.
Omdat dat nog heel recent is kunnen we onze code aanpassen zodat het hsl gebruikt, en als de browser het ondersteund oklch gebruikt.
```CSS
:root {
	--primary: #0d3951;
	--secondary: #de452d;
	--neutral: #e55bea;
}

.primary,
.secondary,
.neutral {
	--dark-2: hsl(from var(--color) h s calc(l - 10));
	--dark-1: hsl(from var(--color) h s calc(l - 5));
	--light-1: hsl(from var(--color) h s calc(l + 10));
	--light-2: hsl(from var(--color) h s calc(l + 20));

	@supports (color: oklch(32.79% 0.063 237.53)) {
		--dark-2: oklch(from var(--color) calc(l - 0.1) c h);
		--dark-1: oklch(from var(--color) calc(l - 0.05) c h);
		--light-1: oklch(from var(--color) calc(l + 0.1) c h);
		--light-2: oklch(from var(--color) calc(l + 0.2) c h);
	}
}

.primary {
	--color: var(--primary);
}

.secondary {
	--color: var(--secondary);
}

.neutral {
	--color: var(--neutral);
}
```
Wat gebeurd hier?
- ik declareer de kleuren in hex code, hsl() color function en oklch() color function accepteren beide hex codes, en zetten die zelf om naar hsl of oklch.
- de @supports kijkt als oklch ondersteund wordt, als dat het geval is, dan wordt dat gebuikt, anders zien we hsl

### Relative colors
relative colors voor hsl en oklch wordt sinds 2024 onderstuend in de major browsers, omdat dat ook recent is kunnen we een fallback maken naar color-mix.
color mix werkt soort gelijk als de hsl() en oklch().  
het neemt een kleur, op die kleur kan je een tint/ filter zetten. deze tint is een andere kleur.  
om donkere en lichtere varianten te maken zal ik black en white gebruiken.
color-mix kan ook een hex kleur nemen en het omzetten naar hsl of oklch
```CSS
/* hsl */
--dark-2: color-mix(in hsl, var(--color) 80%, black 20%);
/* oklch */
--dark-2: color-mix(in oklch, var(--color) 80%, black 20%);
```  

omdat dit een fallback is zal ik in de color-mix hsl gebruken:  
```CSS
:root {
	--primary: #0d3951;
	--secondary: #de452d;
	--neutral: #e55bea;
}

.primary,
.secondary,
.neutral {
	--dark-2: color-mix(in hsl, var(--color) 80%, black 20%);
	--dark-1: color-mix(in hsl, var(--color) 90%, black 10%);
	--light-1: color-mix(in hsl, var(--color) 90%, white 10%);
	--light-2: color-mix(in hsl, var(--color) 80%, white 20%);

	/* comment this @support and the next one to see color-mix() */
	@supports (color: hsl(201, 72%, 18%)) {
		--dark-2: hsl(from var(--color) h s calc(l - 10));
		--dark-1: hsl(from var(--color) h s calc(l - 5));
		--light-1: hsl(from var(--color) h s calc(l + 10));
		--light-2: hsl(from var(--color) h s calc(l + 20));
	}

	/* comment this @support to see hsl() */
	@supports (color: oklch(32.79% 0.063 237.53)) {
		--dark-2: oklch(from var(--color) calc(l - 0.1) c h);
		--dark-1: oklch(from var(--color) calc(l - 0.05) c h);
		--light-1: oklch(from var(--color) calc(l + 0.1) c h);
		--light-2: oklch(from var(--color) calc(l + 0.2) c h);
	}
}

.primary {
	--color: var(--primary);
}

.secondary {
	--color: var(--secondary);
}

.neutral {
	--color: var(--neutral);
}
```
oklch():  
<img width="791" height="400" alt="oklch()" src="https://github.com/user-attachments/assets/553fa509-49f5-4c2d-baac-82b8f474507c" />  
<img width="500" height="100" alt="oklch-inspector" src="https://github.com/user-attachments/assets/047863f2-f2fc-49f9-9e7d-a7835fcc35c8" />


hsl():  
<img width="791" height="400" alt="hsl()" src="https://github.com/user-attachments/assets/2753aed3-3988-4740-a338-f4b04cebb31b" />  
<img width="500" height="100" alt="hsl-inspector" src="https://github.com/user-attachments/assets/5ad47693-5600-4f29-bea9-2d059cf6ed1c" />


color-mix():  
<img width="791" height="400" alt="color-mix()" src="https://github.com/user-attachments/assets/03cff033-ccbf-42fc-ab54-65761aa7a558" />  
<img width="500" height="100" alt="color-mix-inspector" src="https://github.com/user-attachments/assets/a5088fc5-44e1-4055-875e-a631e1cc3bf4" />


het enig nadeel van color-mix is dat het percentages neemt om 2 kleuren te mixen, waardoor je minder controle hebt over de varianten.  
in hsl() en oklch() kan je specifiek aangeven welke waarden veranderen.

Sinds color-mix() en en hsl() beide hsl terug geven zou ik uit deze 2 alleen color-mix() gebruiken, en oklch() als enhancement.


## conclusie
als je op deze manier de kleuren genereet dan is het heel makkelijk om je kleuren aan te passen  
toevoegen van kleuren is ook heel simpel je hebt alleenm dit nodig:  
```CSS
:root {
	--new-color: #0d3951;
}

.new-color{
	--color: var(--new-color);
}
```  
4 regels code geeft je dan, met alleen color-mix() en oklch():
4 oklch kleuren, 4 hsl kleuren als fall back.  
als je alles zou uitschrijven kom je op 2 keer zoveel regels code uit

Het nadeel is dat je dan met classes in HTMl en dezelfde custom property voor alle kleuren moet werken.  
Maar dit kan je oplossen met een loop in SCSS waardoor al deze kleur variaties gemaakt worden met hun eigen custom property name

## Codepen:
- [color function - CSS](https://codepen.io/vrsh/pen/MYyvWBX?editors=0100)
- [color function - SCSS](https://codepen.io/vrsh/pen/gbrxWyN?editors=0100)
- [color function - Progressive Enhanced](https://codepen.io/vrsh/pen/XJdawBM?editors=0100)


## Can I Use
- [hsl - color](https://caniuse.com/?search=hsl)
- [oklch - color](https://caniuse.com/?search=oklch)
- [hsl() - Relative colors](https://caniuse.com/mdn-css_types_color_hsl_relative_syntax)
- [oklch() - Relative colors](https://caniuse.com/mdn-css_types_color_oklch_relative_syntax)