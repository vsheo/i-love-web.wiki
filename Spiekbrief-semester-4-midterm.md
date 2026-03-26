<details>
<summary>STARR</summary>
</details>

# Bewijslast

## Methodisch handelen

### 4.1.1 Richt projecten efficiënt en effectief in volgens de development-lifecycle en houdt rekening met de beschikbare tijd.

> project board opschonen voor volgende team  
> moscow, user story  
> hoeveel grip je hebt op je werk

---

### Arkaive project setup en documentatie
<details>
<summary>STARR</summary>

**Situatie**  
Aan het begin van semester 2 startte ik een eigen project genaamd Arkaive. Omdat mijn aandacht voornamelijk bij mijn cybersecurity minor lag, besteedde ik weinig tijd aan dit project en werkte ik er onregelmatig aan.

**Taak**  
Ik wilde het project goed opzetten zodat ik, ondanks de onregelmatige aandacht, altijd snel weer kon oppakken waar ik gebleven was.

**Actie**  
Ik heb een projectboard opgezet en issue templates aangemaakt met bijbehorende documentatie over waarvoor elke template gebruikt wordt. Daarnaast heb ik de issues geprioriteerd: eerst fonts en kleuren kiezen, daarna designs maken, vervolgens de database opzetten en tot slot API endpoints aanmaken zodat frontend en backend met elkaar kunnen communiceren.

**Resultaat**  
Door het projectboard en de documentatie goed op te zetten kon ik makkelijk terugvinden wat mijn ideeën waren en hoe ik te werk moest gaan. Hoewel ik door de lange tussenpozen soms vergat welke issue template ik nodig had of wat mijn ideeën waren, zorgde de documentatie ervoor dat ik nieuwe issues consistent kon aanmaken op dezelfde manier als voorheen.
</details>

---

### 4.1.2 Combineert principes, standaarden, best-practices en conventies op het gebied van frontend design en development en zet deze flexibel en onderbouwd in om een passende oplossing voor een opdrachtgever te realiseren.

> DRY, PE, hoe import en export je files, wit ruimte, regels per regel centreren text, contrast, contributing en verwijzen naar waar je die afspraken gebruikt

---

### Frontend best practices zoals Atomic Design toepassen op een Python project
<details>
<summary>STARR</summary>

**Situatie (S)**
Tijdens mijn cybersecurity minor kreeg ik een Python leertaak waarbij ik samen met een teamgenoot een lijst van functies werkend moest krijgen. We verdeelden de taken onderling.

**Taak (T)**
Mijn verantwoordelijkheid was om een deel van de functies te implementeren. Al snel merkte ik dat mijn code, verdeeld over slechts 2 bestanden, rommelig en onoverzichtelijk werd.

**Actie (A)**
Ik dacht na over hoe ik de code beter kon indelen en kwam uit op Atomic Design. Ik paste dit als volgt toe:

- **Atoms** -> de kleinste functies, zonder geneste zelfgemaakte functies
- **Molecules** -> functies die een of meerdere atoms bevatten met extra logica
- **Organisms** -> async functies die als slash commands in een Telegram-chat worden uitgevoerd

**Resultaat (R)**
De refactor resulteerde in een goed ingedeelde codebase die makkelijk leesbaar en schaalbaar is. Het was uiteindelijk een goede keuze om de code op deze manier te herstructureren.

**Reflectie (R)**
Ik heb geleerd dat het loont om vooraf na te denken over de structuur van je code. De volgende keer zal ik vóór ik begin al bewuster nadenken over hoe ik mijn code overzichtelijk kan houden, in plaats van achteraf te refactoren.
</details>

---

### DRY code Python
<details>
<summary>STARR</summary>

**Situatie (S)**
Tijdens mijn cybersecurity minor kreeg ik een Python leertaak waarbij ik samen met een teamgenoot een lijst van functies werkend moest krijgen.

**Taak (T)**
Toen ik merkte dat ik dezelfde code meerdere keren nodig had, zoals een functie om een PowerShell command uit te voeren vanuit Python, besloot ik deze te refactoren naar herbruikbare functies.

**Actie (A)**
Ik heb alle code in de vorm van functies geschreven die aangeroepen kunnen worden waar ze nodig zijn. Zo schreef ik bijvoorbeeld een functie om PowerShell command's uit te voeren, die ik uiteindelijk 7 keer hergebruikte in plaats van dezelfde code telkens te herhalen.

**Resultaat (R)**
Dit bleek erg handig toen ik later nieuwe features wilde toevoegen, omdat ik bestaande functies eenvoudig opnieuw kon gebruiken zonder code te dupliceren.

**Reflectie (R)**
Tijdens dit project heb ik ingezien waarom het altijd handig is om met functies te werken, omdat je nooit weet of je die code op een later moment opnieuw nodig hebt.
</details>

---

### Variable font Arkaive
<details>
<summary>STARR</summary>

**Situatie (S)**
Voor mijn eigen project Arkaive was ik op zoek naar een geschikt font voor de website, zodat ik dit ook in mijn designs kon gebruiken en vooraf kon zien hoe het eindresultaat eruit zou zien.

**Taak (T)**
Ik moest een font kiezen dat zowel in de designs als op de website gebruikt kon worden.

**Actie (A)**
Tijdens het uitkiezen van een font dacht ik terug aan een workshop van Koop en besloot me te verdiepen in variable fonts. Uiteindelijk koos ik voor Roboto Flex als variable font, zodat ik maar een font file hoef te importeren en via CSS zelf alle variaties zoals bold en italic kan instellen.

**Resultaat (R)**
Ik heb nu een variable font waarmee ik alle gewenste fontvariaties zelf kan aanmaken in CSS. Daarnaast ontdekte ik dat er CLI tools bestaan om variable font files kleiner te maken, maar hier heb ik dit keer geen tijd aan besteed.

**Reflectie (R)**
Ik heb meer geleerd over variable fonts en hoe je kunt herkennen of een font een variable font is. Ook ontdekte ik dat variable fonts veel extra's bevatten die je mogelijk niet nodig hebt. De volgende keer wil ik de CLI tool gebruiken om de font file te verkleinen.
</details>

---

### 4.1.3 Bewaakt belangen van eindgebruikers, valideert door middel van testen en verwerkt testresultaten.

> alles wat testing is, gerichtheid op de gebruiker. contrast performance. pr daarin staat testen die je oppakt.  
> een verhaal hoe je test om rekening te houden voor de eind gebruiker

---

### Color palette Arkaive
<details>
<summary>STARR</summary>

**Situatie (S)**
Voor mijn eigen project Arkaive wilde ik eerst een kleurenpalette bepalen voordat ik begon met het maken van designs, zodat de kleuren direct in de designs gebruikt konden worden.

**Taak (T)**
Het was mijn eigen verantwoordelijkheid om een passende kleurenpalette te kiezen die professioneel overkomt en de gebruiker het gevoel geeft dat de website betrouwbaar is.

**Actie (A)**
Ik heb eerst onderzocht welk gevoel verschillende kleuren oproepen bij mensen. Daarna probeerde ik verschillende kleurenpaletten uit in CodePen om te zien hoe de kleuren op en naast elkaar eruitzien en om het contrast te controleren. Uiteindelijk koos ik voor 2 hoofdkleuren, donkergrijs en goudgeel, elk met 4 extra varianten. Ik koos bewust voor 2 hoofdkleuren zodat ik makkelijker kon zorgen dat alle kleurcombinaties voldoende contrast hebben.

**Resultaat (R)**
Ik had een duidelijke kleurenpalette waarmee ik kon beginnen aan de designs. Tijdens het proces merkte ik echter dat het vrijwel onmogelijk is om alle kleurcombinaties een goed contrast te geven.

**Reflectie (R)**
Ik heb geleerd dat het niet realistisch is om te proberen alle kleurcombinaties goed contrast te geven. De volgende keer zal ik direct regels opstellen welke kleuren nooit op elkaar mogen staan, in plaats van te proberen alle combinaties werkend te krijgen.
</details>
ook voor 4.1.2

---

### Controls terugbrengen na interactie (Hackathon)
<details>
<summary>STARR</summary>

**Situatie (S)**
Tijdens een hackathon teamproject had een teamgenoot al de functionaliteit gemaakt om controls te tonen die uitleggen welke interacties mogelijk zijn met een 3D object. Deze controls verdwenen na de eerste interactie en kwamen nooit meer terug.

**Taak (T)**
Ik pakte het issue op om een manier te maken waarop de gebruiker de controls terug kon brengen op het scherm.

**Actie (A)**
Ik voegde een info button toe waarmee de controls teruggebracht kunnen worden. Tijdens het testen ontdekte ik dat de afbeeldingen die de controls aanwijzen versleept konden worden, wat de gebruikerservaring verminderde. Dit loste ik op met `pointer-events: none` op de afbeeldingen en `user-select: none` op de container. Tijdens de PR review gaf mijn team feedback om het verdwijnen en terugkomen van de controls vloeiender te maken. Dit heb ik verwerkt door een fade-in/out animatie toe te voegen, het `click` event te vervangen door `mousedown` en een `aria-label` aan de knop toe te voegen.

**Resultaat (R)**
Het eindresultaat zijn controls die de gebruiker uitleggen welke interacties mogelijk zijn met het 3D object, zonder dat de gebruiker per ongeluk iets doet wat niet de bedoeling is of de gebruikerservaring vermindert.

**Reflectie (R)**
Tijdens de coding spike werkte ik gehaast, waardoor ik bepaalde dingen over het hoofd zag zoals een transitie. De volgende keer wil ik niet alleen letten op wat er niet mis mag gaan, maar ook bewust aandacht besteden aan kleine verbeteringen die de gebruikerservaring verbeteren.
</details>

---

Extra
- [PR getest](https://github.com/Nayomekaia/Hackathon/pull/36) en feedback gegeven

---

## Samenwerken

### 4.2.1 Organiseert samenwerking, reflecteert op efficiëntie en effectiviteit en stuurt bij waar nodig.

> campvuur en retrospect, inhoeverre je hebt gedacht over de manier van samen werken verbeteren

### 4.2.2 Draagt verantwoording voor eigen en teamresultaten en stuurt verwachtingen van belanghebbenden.

> taken optijd af. geven ebn verwerken van feedback

### 4.2.3 Houdt rekening met diversiteit binnen teams en handelt respectvol naar anderen.

> mentor programma

---

## Communiceren

### 4.3.1 Betrekt gesprekspartners, luistert, vat samen, verifieert en vraagt door tot een boodschap helder is.

> sprint review, contact met de opdracht gever en hoe je met die feedback omgaat

### 4.3.2 Presenteert en onderbouwt op overtuigende wijze ontwerpkeuzes, eigen ideeën en producten passend bij het publiek.

> technische docs  
> alles wat je hebt gepresenteerd tijdens de opleiding. mooiste, aan verschillende typen doelgroepen presenteren  
> sprint review voorbereiding  
> expert review hoe je daar hebt gepresenteerd

### 4.3.3 Documenteert op professionele wijze en bespreekt voortgang met belanghebbenden.

> pull request maybe retrospect  
> commit messages, pull requests en issues  
> readme contibuting en hand over ook

---

## Probleemoplossend vermogen

### 4.4.1 Analyseert een vraag, signaleert knelpunten, kiest onderbouwd oplossingsrichting en valideert resultaten.

> user stories, filter component, coding spike  
> gaat om knel punten die je tegen komt. hoe je met de team contact op neemt en hoe je daarmee omgaat  
> je stappen plan die je standaard neemt  
> star reflectie

### 4.4.2 Schetst om gedachten en processen bespreekbaar te maken, abstracte begrippen over te brengen en de oplossingsrichting inzichtelijk te maken.

> schetsen en redigns zoeken coding spike issues en filter figma

### 4.4.3 Bedenkt en implementeert complexe frontend code en gebruikt daarbij de fundamentele principes van het web, API's, databases, tools en frameworks.

> verbetering op CSS colors  
> laat de meeste interesante code zien, laat zien waar je van alles met elkaar combineert. moet kunnen uitleggen  
> als gevraagd wordt voor iets soortgelijks

---

## Lerend vermogen

### 4.5.1 Blijft op de hoogte van internationale ontwikkelingen in het vakgebied, omarmt verandering en maakt zelfstandig keuzes over eigen ontwikkeling.

> codepen mini projects met link naar blog waar ik zelf test
> artiekelen noemen en zeggen wat je hebt meegenomen
> onder begeleiding, wat voor type frontender ben jij. na sem 4 moet je duidelijk antwoord op kunnen geven
> CSS weekly frontend focus blogs

### 4.5.2 Maakt zelfstandig nieuwe materie eigen, gebruikt dit bij beroepstaken, deelt ervaring met belanghebbenden en leert van anderen.

> bij mentor programma issues met linkjes

### 4.5.3 Kent eigen capaciteiten en beperkingen, waardeert het vermogen van anderen, maakt dit bespreekbaar en schakelt zelfstandig hulp in waar nodig.

> inschatten van je eigen niveau opzichte van alle andere studenten  
> waarmee ben ik bezeig wat doen anderen. wat kan ik dat andere niet kunnen. wat zet mij apart van anderen
