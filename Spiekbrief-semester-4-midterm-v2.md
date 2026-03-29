# Bewijslast

## Methodisch handelen

### 4.1.1 Richt projecten efficiënt en effectief in volgens de development-lifecycle en houdt rekening met de beschikbare tijd.

#### Hoofdbewijslast: Arkaive project workflow en documentatie
<details>
<summary>STARR</summary>

**Situatie**  
Aan het begin van semester 2 startte ik een eigen project genaamd Arkaive. Omdat mijn aandacht voornamelijk bij mijn cybersecurity minor lag, besteedde ik weinig tijd aan dit project en werkte ik er onregelmatig aan

**Taak**  
Ik wilde het project goed opzetten zodat ik, ondanks de onregelmatige aandacht, altijd snel weer kon oppakken waar ik gebleven was.

**Actie**  
Ik heb een projectboard opgezet en issue templates aangemaakt met bijbehorende documentatie over waarvoor elke template gebruikt wordt. Daarnaast heb ik de issues geprioriteerd: eerst fonts en kleuren kiezen, daarna designs maken, vervolgens de database opzetten en tot slot API endpoints aanmaken zodat frontend en backend met elkaar kunnen communiceren.

**Resultaat**  
Door het projectboard en de documentatie goed op te zetten kon ik makkelijk terugvinden wat mijn ideeën waren en hoe ik te werk moest gaan. Hoewel ik door de lange tussenpozen soms vergat welke issue template ik nodig had of wat mijn ideeën waren, zorgde de documentatie ervoor dat ik nieuwe issues consistent kon aanmaken op dezelfde manier als voorheen

Bewijs:
- [issue templates documentatie](https://github.com/vsheo/Arkaive/blob/main/docs/workflow/issue-templates.md)
- [issue templates](https://github.com/vsheo/Arkaive/tree/main/.github/ISSUE_TEMPLATE)

<details>
<summary>Projectboard overzicht</summary>

![411-arkaive-projectboard](https://github.com/user-attachments/assets/d4a297e2-a476-4010-9777-9357cc7b1294)
</details>

<details>
<summary>Epic template</summary>

![411-arkaive-epic](https://github.com/user-attachments/assets/1ef898fb-b379-4577-9577-a3ceb4d73614)
</details>

<details>
<summary>User story template</summary>

![411-arkaive-user-story](https://github.com/user-attachments/assets/977610ca-08c1-483d-9f55-bec360e0b382)
</details>

<details>
<summary>Task template</summary>

![411-arkaive-task](https://github.com/user-attachments/assets/9154ecb1-f8cf-446e-b096-7c2d6ebe5d0b)
</details>

<details>
<summary>Blog delen op projectboard</summary>

![projectboard blog delen](https://github.com/user-attachments/assets/74834cd5-1a55-47b7-9167-5e43ce18821a)
</details>

</details>

---

### 4.1.2 Combineert principes, standaarden, best-practices en conventies op het gebied van frontend design en development en zet deze flexibel en onderbouwd in om een passende oplossing voor een opdrachtgever te realiseren.

#### Hoofdbewijslast: Frontend best practices zoals Atomic Design toepassen op een Python project
<details>
<summary>STARR</summary>

**Situatie (S)**  
Tijdens mijn cybersecurity minor kreeg ik een Python leertaak waarbij ik samen met een teamgenoot een lijst van functies werkend moest krijgen. We verdeelden de taken onderling.
<details>
<summary>Trello Python eindopdracht</summary>

![412-trello-python-eind-opdracht](https://github.com/user-attachments/assets/e74568c8-3182-4fb0-9827-e3752c9e7bb0)
</details>

**Taak (T)**  
Mijn verantwoordelijkheid was om een deel van de functies te implementeren. Al snel merkte ik dat mijn code, verdeeld over slechts 2 bestanden, rommelig en onoverzichtelijk werd.

**Actie (A)**  
Ik dacht na over hoe ik de code beter kon indelen en kwam uit op Atomic Design. Ik paste dit als volgt toe:

- **Atoms** -> de kleinste functies, zonder geneste zelfgemaakte functies
- **Molecules** -> functies die een of meerdere atoms bevatten met extra logica
- **Organisms** -> async functies die als slash commands in een Telegram-chat worden uitgevoerd

[refactor volgens atomic design](https://github.com/vsheo/Minor-AD-CS-blok-3/issues/33) 
<details>
<summary>Python atomic refactor</summary>

![412-python-atomic-refactor](https://github.com/user-attachments/assets/55e7518d-8692-4cb2-806c-6fd25b9bcebb)
</details>


**Resultaat (R)**  
De refactor resulteerde in een goed ingedeelde codebase die makkelijk leesbaar en schaalbaar is. Het was uiteindelijk een goede keuze om de code op deze manier te herstructureren.

[code in github](https://github.com/vsheo/Minor-AD-CS-blok-3/tree/main/pythonTelegramBot)
<details>
<summary>Screenshot atomic design</summary>

![412-screenshot-atomic-design](https://github.com/user-attachments/assets/390efc7e-d11a-4b8b-a012-b6cbb04103be)
</details>


**Reflectie (R)**  
Ik heb geleerd dat het loont om vooraf na te denken over de structuur van je code. De volgende keer zal ik vóór ik begin al bewuster nadenken over hoe ik mijn code overzichtelijk kan houden, in plaats van achteraf te refactoren.
</details>

#### Aanvullend bewijs: DRY code Python
<details>
<summary>STARR</summary>

**Situatie (S)**  
Tijdens mijn cybersecurity minor kreeg ik een Python leertaak waarbij ik samen met een teamgenoot een lijst van functies werkend moest krijgen.

**Taak (T)**  
Toen ik merkte dat ik dezelfde code meerdere keren nodig had, zoals een functie om een PowerShell command uit te voeren vanuit Python, besloot ik deze te refactoren naar herbruikbare functies.

**Actie (A)**  
Ik heb alle code in de vorm van functies geschreven die aangeroepen kunnen worden waar ze nodig zijn. Zo schreef ik bijvoorbeeld een functie om PowerShell command's uit te voeren, die ik uiteindelijk 7 keer hergebruikte in plaats van dezelfde code telkens te herhalen.

[run powershell command functie](https://github.com/vsheo/Minor-AD-CS-blok-3/blob/6ae953a9fdb11a3d6a45e35f3e8f3aeaac124778/pythonTelegramBot/molecules.py#L159-L171)  
<details>
<summary>PowerShell functie</summary>

![412-powershell-functie](https://github.com/user-attachments/assets/1eddb6bb-4891-4bbc-b6cb-5343972517b1)
</details>

<details>
<summary>Functie gebruikt 1</summary>

![412-functie-gebruikt-1](https://github.com/user-attachments/assets/7e9c5dc4-1991-4329-b267-fe5cca51934c)
</details>

<details>
<summary>Functie gebruikt 2</summary>

![412-functie-gebruikt-2](https://github.com/user-attachments/assets/5e7c7fca-3bb6-4f9c-af58-c2e0f9dbfc9a)
</details>

**Resultaat (R)**  
Dit bleek erg handig toen ik later nieuwe features wilde toevoegen, omdat ik bestaande functies eenvoudig opnieuw kon gebruiken zonder code te dupliceren.

<details>
<summary>Functie die later gemaakt werd 1</summary>

![412-functie-die-later-kwam-1](https://github.com/user-attachments/assets/b8927b71-55fd-408c-8ae6-95d3cc792454)
</details>

<details>
<summary>Functie die later gemaakt werd 2</summary>

![412-functie-die-later-kwam-2](https://github.com/user-attachments/assets/d27e0d01-679c-4142-b63b-68a902a12241)
</details>

**Reflectie (R)**  
Tijdens dit project heb ik ingezien waarom het altijd handig is om met functies te werken, omdat je nooit weet of je die code op een later moment opnieuw nodig hebt.
</details>

#### Aanvullend bewijs: Variable font Arkaive
<details>
<summary>STARR</summary>

**Situatie (S)**  
Voor mijn eigen project Arkaive was ik op zoek naar een geschikt font voor de website, zodat ik dit ook in mijn designs kon gebruiken en vooraf kon zien hoe het eindresultaat eruit zou zien.

**Taak (T)**  
Ik moest een font kiezen dat zowel in de designs als op de website gebruikt kon worden.

[font zoeken user story](https://github.com/vsheo/Arkaive/issues/15)
<details>
<summary>Brand font</summary>

![412-brand-font](https://github.com/user-attachments/assets/6e88d2f1-74a2-4b40-9a43-e23df643681f)
</details>


**Actie (A)**  
Tijdens het uitkiezen van een font dacht ik terug aan een workshop van Koop en besloot me te verdiepen in variable fonts. Uiteindelijk koos ik voor Roboto Flex als variable font, zodat ik maar een font file hoef te importeren en via CSS zelf alle variaties zoals bold en italic kan instellen.

<details>
<summary>Verdiepen in variable fonts</summary>

![412-verdiepen-in-variable-fonts](https://github.com/user-attachments/assets/0b68b0b9-990d-49cf-ba6f-801ebc387424)
</details>


**Resultaat (R)**  
Ik heb nu een variable font waarmee ik alle gewenste fontvariaties zelf kan aanmaken in CSS. Daarnaast ontdekte ik dat er CLI tools bestaan om variable font files kleiner te maken, maar hier heb ik dit keer geen tijd aan besteed.

**Reflectie (R)**  
Ik heb meer geleerd over variable fonts en hoe je kunt herkennen of een font een variable font is. Ook ontdekte ik dat variable fonts veel extra's bevatten die je mogelijk niet nodig hebt. De volgende keer wil ik de CLI tool gebruiken om de font file te verkleinen.
</details>

---

### 4.1.3 Bewaakt belangen van eindgebruikers, valideert door middel van testen en verwerkt testresultaten.

#### Hoofdbewijslast: Controls terugbrengen na interactie (Hackathon)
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

[github issue](https://github.com/Nayomekaia/Hackathon/issues/24) 
[github Pull request](https://github.com/Nayomekaia/Hackathon/pull/39)
<details>
<summary>Full PR image</summary>

![413-controls-pr-feedback verwerkt](https://github.com/user-attachments/assets/2f866f06-170e-45af-aee8-ac54a409896d)
</details>
</details>

#### Aanvullend bewijs: Color palette Arkaive
<details>
<summary>STARR</summary>

**Situatie (S)**  
Voor mijn eigen project Arkaive wilde ik eerst een kleurenpalette bepalen voordat ik begon met het maken van designs, zodat de kleuren direct in de designs gebruikt konden worden.

<details>
<summary>Brand colors user story</summary>

![413-brand-colors-user-story](https://github.com/user-attachments/assets/6b18d84b-c5f3-471d-9e77-da97adee7955)
</details>

**Taak (T)**  
Het was mijn eigen verantwoordelijkheid om een passende kleurenpalette te kiezen die professioneel overkomt en de gebruiker het gevoel geeft dat de website betrouwbaar is.

**Actie (A)**  
Ik heb eerst onderzocht welk gevoel verschillende kleuren oproepen bij mensen. Daarna probeerde ik verschillende kleurenpaletten uit in CodePen om te zien hoe de kleuren op en naast elkaar eruitzien en om het contrast te controleren. Uiteindelijk koos ik voor 2 hoofdkleuren, donkergrijs en goudgeel, elk met 4 extra varianten. Ik koos bewust voor 2 hoofdkleuren zodat ik makkelijker kon zorgen dat alle kleurcombinaties voldoende contrast hebben.

<details>
<summary>Effect of color</summary>

![413-effect-of-color](https://github.com/user-attachments/assets/39b3b9b7-1c8d-4e7c-ab17-33adc810bab1)
</details>

[testen in codepen](https://codepen.io/vrsh/pen/ZYOxwvE)

<details>
<summary>Palettes</summary>

![413-palette-1](https://github.com/user-attachments/assets/c572d069-651a-4d30-bfac-4711f8b69b1a)
![413-palette-2](https://github.com/user-attachments/assets/658a041f-2fcc-4b72-9e6e-8626892173ca)
![413-palette-3](https://github.com/user-attachments/assets/9705fb49-624f-4686-a5ae-d6894e2d0643)
![413-palette-4](https://github.com/user-attachments/assets/dee8006d-6cdd-48c7-8b6a-d9b72c1f1f70)
![413-palette-5](https://github.com/user-attachments/assets/da937c60-8da6-46bc-ad0e-462d89f708ab)
</details>

**Resultaat (R)**  
Ik had een duidelijke kleurenpalette waarmee ik kon beginnen aan de designs. Tijdens het proces merkte ik echter dat het vrijwel onmogelijk is om alle kleurcombinaties een goed contrast te geven.

<details>
<summary>Palette final</summary>

![413-palette-final](https://github.com/user-attachments/assets/91a36c49-533e-4ead-9eef-0313ba409792)
</details>

**Reflectie (R)**  
Ik heb geleerd dat het niet realistisch is om te proberen alle kleurcombinaties goed contrast te geven. De volgende keer zal ik direct regels opstellen welke kleuren nooit op elkaar mogen staan, in plaats van te proberen alle combinaties werkend te krijgen.

[brand colors github issue](https://github.com/vsheo/Arkaive/issues/14)

</details>

#### Aanvullend bewijs
- [PR getest](https://github.com/Nayomekaia/Hackathon/pull/36) en feedback gegeven

---

## Samenwerken

### 4.2.1 Organiseert samenwerking, reflecteert op efficiëntie en effectiviteit en stuurt bij waar nodig.

#### Hoofdbewijslast: Samenwerken aan risicomanagement opdracht
<details>
<summary>STARR</summary>

**Situatie (S)**  
Tijdens mijn cybersecurity minor kreeg ik wekelijks een risicomanagement opdracht samen met Muazma, met elke donderdag een deadline. De opdrachten werden op maandag gegeven en bestonden uit meerdere deeltaken per week, zoals het opstellen van een scope, een assetregister en het bepalen van kroonjuwelen.

**Taak (T)**  
Omdat Muazma naast cybersecurity ook HRM studeert, had ze soms na de maandagles nog een les voor haar andere studie. Ik probeerde in dat geval samen met haar een moment in te plannen waarop we aan de opdracht konden werken.

**Actie (A)**  
De eerste twee weken probeerde ik de opdrachten thuis zelf te maken en deze daarna op woensdag te vergelijken met Muazma, onze vaste dag om samen naar school te komen en in het Wibauthuis te werken. Tijdens het vergelijken merkte ik echter dat ik veel over het hoofd zag omdat ik toen nog weinig wist van cybersecurity, waardoor ik dubbel werk deed. Daarna besloot ik om de opdrachten niet meer thuis voor te bereiden, maar direct samen met Muazma te maken. Zo kon ik haar vragen of ik de goede richting op ging voordat ik ergens mee begon.

**Resultaat (R)**  
We hebben alle wekelijkse deadlines gehaald. Door samen te werken in plaats van apart zag ik meer risico's in het casusdocument en voorkwam ik dubbel werk.

[projectboard met filter op risicomanagement issues](https://github.com/users/vsheo/projects/20/views/2?filterQuery=label%3Arisicomanagement)
<details>
<summary>Risicomanagement in [trello board](https://trello.com/b/LoYPZU38/duo-blok-3)</summary>

[trello board](https://trello.com/b/LoYPZU38/duo-blok-3)

![421-risico-1](https://github.com/user-attachments/assets/dac3c2bb-e03a-4131-958c-94712445a738)
![421-risico-2](https://github.com/user-attachments/assets/09def4e3-fecf-46f6-856a-08b6687cf288)
![421-risico-3](https://github.com/user-attachments/assets/a4ced517-ffa8-45c0-83eb-5945c0ec0297)
![421-risico-4](https://github.com/user-attachments/assets/ac3350ec-4f51-4e5d-928b-9655ae799ce5)
![421-risico-logboek-1](https://github.com/user-attachments/assets/1ce79152-ea5d-4e55-9212-63426186173a)
![421-risico-logboek-2](https://github.com/user-attachments/assets/c259e2a6-d7b7-498b-8d86-4092b6cc3197)
</details>

**Reflectie (R)**  
Ik heb geleerd dat risicomanagement een belangrijk onderdeel is van cybersecurity in het werkveld, maar dat mijn interesse vooral ligt bij het technische gedeelte zoals security testen. Het documenteren van risico's, toetsen aan wetgeving en management overtuigen van aanpassingen spreekt me minder aan. Dit heeft me geholpen een duidelijker beeld te krijgen van de richting waarin ik me verder wil ontwikkelen. Bij dit opdracht heeft Muazma me meer kunnen helpen omdat zij als cybersecurity student hier al meer kennis over had. Ik denk dat ik deze opdracht zonder haar niet had kunnen afmaken.

[eindraport in portflow](https://dlo.mijnhva.nl/d2l/common/dialogs/quickLink/quickLink.d2l?ou=6606&type=lti&rcode=5A5AD6A8-DE14-49BB-9121-D347F48A3226-1581090&srcou=6606&launchFramed=1&framedName=Portflow)  
[risicomanagement files op github](https://github.com/vsheo/Minor-AD-CS-blok-3/tree/main/risicomanagement)  
<details>
<summary>path in portflow</summary>

![image](https://github.com/user-attachments/assets/1e9bac76-e473-499e-af08-61ab73c8b529)
</details>
</details>

---

### 4.2.2 Draagt verantwoording voor eigen en teamresultaten en stuurt verwachtingen van belanghebbenden.

#### Hoofdbewijslast: Feedback geven en ontvangen tijdens hackathon
<details>
<summary>STARR</summary>

**Situatie (S)**  
Tijdens de CMD FDND hackathon voor Nebula Explorer maakten we in een team van 4 personen in 3,5 dag een website. We werkten met ThreeJS en hanteerden een werkwijze met pull requests voor alle wijzigingen.

**Taak (T)**  
Als er een PR werd aangemaakt probeerde ik deze zo snel mogelijk te reviewen. Dit deed ik uit eigen initiatief, omdat ik zag dat snelle reviews belangrijk waren om de voortgang van het team niet op te houden.

**Actie (A)**  
Wanneer er een PR klaarstond zette ik mijn eigen werk even stil om de review te doen. Als ik dezelfde persoon een tweede keer om feedback hoorde vragen, prioriteerde ik die review direct. Omdat we met ThreeJS werkten en ik de code niet altijd volledig begreep, testte ik de wijzigingen in de browser om te controleren of alles werkte, ook al kon ik dan geen diepgaande code feedback geven. Daarnaast verwerkte ik zelf ook feedback die ik ontving op mijn eigen PRs. In totaal gaf ik feedback op 8 PRs en ontving ik feedback op 2 PRs, van de 18 gesloten PRs in totaal.

**Resultaat (R)**  
Door snel te reviewen werd niemand te lang opgehouden. Daarnaast zorgde het ervoor dat er nooit te veel open PRs of wijzigingen tegelijk waren, waardoor merge conflicts beperkt bleven.

**Reflectie (R)**  
Ik heb geleerd dat het actief bijhouden van PR reviews een grote impact heeft op de voortgang van een team, vooral tijdens een korte hackathon. De volgende keer zal ik dezelfde aanpak hanteren.

<details>
<summary>Feedback gegeven</summary>

- [PR 41](https://github.com/Nayomekaia/Hackathon/pull/41)
- [PR 40](https://github.com/Nayomekaia/Hackathon/pull/40)
- [PR 38](https://github.com/Nayomekaia/Hackathon/pull/38)
- [PR 36](https://github.com/Nayomekaia/Hackathon/pull/36)
- [PR 33](https://github.com/Nayomekaia/Hackathon/pull/33)
- [PR 8](https://github.com/Nayomekaia/Hackathon/pull/8)
- [PR 15](https://github.com/Nayomekaia/Hackathon/pull/15)
- [PR 17](https://github.com/Nayomekaia/Hackathon/pull/17)

**image versie van PR's**
<details>
<summary>PR review 1</summary>

![422-pr-review-1](https://github.com/user-attachments/assets/425849bc-5361-4928-b666-1485633b10e0)
</details>

<details>
<summary>PR review 2</summary>

![422-pr-review-2](https://github.com/user-attachments/assets/dc30de38-1890-404f-8dbf-ab8d968cb358)
</details>

<details>
<summary>PR review 3</summary>

![422-pr-review-3](https://github.com/user-attachments/assets/9eca08f7-fbf0-4674-adb1-bed06ee53f63)
</details>

<details>
<summary>PR review 4</summary>

![422-pr-review-4](https://github.com/user-attachments/assets/d61c0521-58a1-4e64-8564-8552ac9d7406)
</details>

<details>
<summary>PR review 5</summary>

![422-pr-review-5](https://github.com/user-attachments/assets/6ff544fb-4f17-43af-8200-18f84c8c109b)
</details>

<details>
<summary>PR review 6</summary>

![422-pr-review-6](https://github.com/user-attachments/assets/86586123-a7eb-4e31-a4e9-ef4fc672ccc5)
</details>

<details>
<summary>PR review 7</summary>

![422-pr-review-7](https://github.com/user-attachments/assets/393ba3ab-d1ca-4a19-b907-ce37529cc005)
</details>

<details>
<summary>PR review 8</summary>

![422-pr-review-8](https://github.com/user-attachments/assets/82761faf-add1-4201-be47-ad66e4471783)
</details>


</details>

<details>
<summary>Feedback ontvangen en verwerkt</summary>

- [PR 39](https://github.com/Nayomekaia/Hackathon/pull/39)
- [PR 13](https://github.com/Nayomekaia/Hackathon/pull/13)

<details>
<summary>PR feedback verwerkt 1</summary>

![422-pr-feedback-verwerkt-1](https://github.com/user-attachments/assets/898028ad-1278-4e4b-847b-c2f487e704b8)
</details>

<details>
<summary>PR feedback verwerkt 2</summary>

![422-pr-feedback-verwerkt-2](https://github.com/user-attachments/assets/6116c8e8-204b-4cc1-82da-d3f3ba93c809)
</details>


</details>

</details>

---

### 4.2.3 Houdt rekening met diversiteit binnen teams en handelt respectvol naar anderen.

#### Hoofdbewijslast: Teamgenoot begeleiden tijdens Python opdracht
<details>
<summary>STARR</summary>

**Situatie (S)**  
Tijdens een Python teamopdracht voor mijn cybersecurity minor merkte ik dat mijn teamgenoot Muazma moeite had met mijn code begrijpen. Ze riep functies aan in bestanden zonder deze te importeren, en begreep niet wat het verschil was tussen zelfgemaakte functies en functies uit imports. Zo werkte bijvoorbeeld `time.time()` in één file maar niet in een andere, omdat die geen `import time` had.

**Taak (T)**  
Omdat het een teamopdracht was en ik zag dat ze de stof niet begreep, voelde ik me verantwoordelijk om het haar uit te leggen zodat we samen verder konden werken.

**Actie (A)**  
Ik ben samen met haar opnieuw begonnen met coderen en liet haar zien hoe ik documentatie en voorbeelden opzocht. Toen ik merkte dat ze functies probeerde aan te roepen die alleen op mijn laptop bestonden, begreep ik dat ze de Python basis nog niet volledig begreep. Ik adviseerde haar om alles in één file te houden met gerelateerde code bij elkaar, zodat ze de code beter kon overzien en begrijpen.

**Resultaat (R)**  
Uiteindelijk kon Muazma zelfstandig 3 functionaliteiten schrijven en deze uitleggen tijdens het aftekenen.

**Reflectie (R)**  
Ik heb geleerd dat ik zelf gewend ben code op te splitsen in functies en bestanden voor meer overzicht, maar dat dit juist onoverzichtelijk is voor iemand die Python en programmeren nog niet goed begrijpt. De volgende keer zal ik eerder rekening houden met het niveau van mijn teamgenoot bij het bepalen van de codestructuur.

<details>
<summary>Python mijn versie</summary>

[code op github](https://github.com/vsheo/Minor-AD-CS-blok-3/tree/main/pythonTelegramBot)  
![421-python-mijn-versie](https://github.com/user-attachments/assets/904da971-08b5-413e-8d59-5ce1c5b7cddc)
</details>

[INCOMPLEET] muazma's versie van dezelfde code op github

</details>

---

## Communiceren

### 4.3.1 Betrekt gesprekspartners, luistert, vat samen, verifieert en vraagt door tot een boodschap helder is.

#### Hoofdbewijslast: Database feedback vragen bij FDND Agency
<details>
<summary>STARR</summary>

**Situatie (S)**  
Voor mijn eigen project Arkaive had ik een database opgezet in Supabase. Omdat ik tijdens deze periode een minor volgde had ik niemand in mijn directe omgeving om feedback op mijn database te vragen. Op een vrijdag ging ik naar FDND Agency om te kijken of ik iemand kon vinden die feedback kon geven.

**Taak (T)**  
Ik wilde weten of mijn database opzet correct was voordat ik verder ging met het project, zodat ik niet op een verkeerd fundament verder zou bouwen.

**Actie (A)**  
Ik legde eerst het Arkaive project uit aan Justus en Joost en liet mijn designs zien. Daarna liet ik zien hoe ik van een sitemap naar een datamodel en vervolgens naar een dataschema was gekomen. Justus gaf aan dat de `author_handle` een onnodige secundaire koppeling was tussen de article en author tabel, omdat `author_id` al voldoende is. Hij noemde dat ik een SQL LEFT JOIN kon gebruiken om de `author_handle` toch op te halen. Omdat ik niet wist wat een LEFT JOIN was, vroeg ik Justus dit verder uit te leggen. Ik zocht daarna een voorbeeld op internet op en Justus bevestigde dat dit een goede uitleg was. Omdat ik FastAPI gebruik, gaf Justus aan dat ik dit via Python moest aanpakken in plaats van puur SQL. Dit zette me aan het denken over wat ik nog meer met SQL kon doen, waardoor ik ontdekte dat ik data in tabellen kon aanpassen via de Supabase SQL editor. Vervolgens onderzocht ik of ik de slug via SQL kon laten genereren en limieten kon instellen op de varchars. Dit heb ik uiteindelijk ook geïmplementeerd via SQL queries in de Supabase SQL editor, zodat de data in de kolommen correct wordt opgeslagen. Alle feedback en vervolgvragen heb ik gedocumenteerd en als nieuwe issues aangemaakt.

[Arkaive Hi-Fi in figma](https://www.figma.com/design/qY60q86fxdFeRO5ZMdGyJt/Designs?node-id=0-1&t=3YxWAFeNNKYVjEm6-1)
<details>
<summary>Arkaive hifi Figma</summary>

![431-arkaive-hifi-figma](https://github.com/user-attachments/assets/31c95873-f637-48aa-9368-537b7c0560f0)
</details>

[data model issue](https://github.com/vsheo/Arkaive/issues/26)
<details>
<summary>Data model</summary>

![Image](https://github.com/user-attachments/assets/4ad64f37-3b8c-4f5f-8ca6-a09dfe348f79)
</details>

[Data model to SQL issue](https://github.com/vsheo/Arkaive/issues/27)
<details>
<summary>Data schema</summary>

![431-data-schema](https://github.com/user-attachments/assets/e8072782-2e34-4459-9613-19df2a0a2adb)
</details>

<details>
<summary>Docent feedback op database</summary>

![431-docent-feedback-database](https://github.com/user-attachments/assets/cf5b453d-e89f-4057-a1a5-091f700005fb)
</details>

**Resultaat (R)**  
Ik heb nu een database waarop ik kan vertrouwen en die goed zal werken als fundament voor het verdere project.

**Reflectie (R)**  
Ik heb geleerd dat koppelingen tussen tabellen standaard via één foreign key verlopen, en dat je extra velden uit een andere tabel kunt ophalen via SQL in plaats van een extra koppeling te leggen. Daarnaast heb ik ontdekt dat je SQL ook kunnen gebruiken om instellingen op je tabellen te plaatsen, zoals limieten op kolommen of het automatisch genereren van slugs. De volgende keer zal ik zeker weer bewust feedback vragen, ook als dat betekent dat ik daar extra moeite voor moet doen.
</details>

[INCOMPLEET] hackathon samen brainstorm issue

---

### 4.3.2 Presenteert en onderbouwt op overtuigende wijze ontwerpkeuzes, eigen ideeën en producten passend bij het publiek.

#### Hoofdbewijslast: Weekly hack presentatie: Firefox 148
<details>
<summary>STARR</summary>

**Situatie (S)**  
Tijdens mijn cybersecurity minor was er wekelijks een "Weekly Hack" waarbij iedereen een PowerPoint presentatie moest voorbereiden. Op maandag werd willekeurig gekozen wie er die week mocht presenteren. Het publiek bestond uit medestudenten en docenten cybersecurity.

**Taak (T)**  
De opdracht was om elke week een presentatie voorbereid te hebben. Omdat het onderwerp vrij te kiezen was, zocht ik bewust iets dat aansloot bij mijn eigen studie FDND en mij persoonlijk ook interesseerde.

**Actie (A)**  
Ik vond het onderwerp op security.nl: Firefox 148 met de nieuwe Sanitizer API en opties om AI-functies uit te zetten. De Sanitizer API biedt betere bescherming tegen XSS aanvallen, wat directe relevantie heeft voor cybersecurity. De AI killswitch geeft gebruikers de mogelijkheid om AI functies in de browser uit te zetten. Om me goed voor te bereiden maakte ik een speaker notes bestand met per slide de punten en tekst die ik moest aanhalen, zodat ik de presentatie goed kon structureren en niet vergat wat ik wilde zeggen.

**Resultaat (R)**  
De presentatie verliep goed. De docenten vonden het een passend onderwerp voor mijn studie FDND, omdat het raakvlakken had met zowel cybersecurity als frontend development. Tijdens de presentatie kreeg ik ook een vraag van een medestudent of de Sanitizer API open source was en of hij die ook kon gebruiken. Ik gaf aan dat ik niet zeker wist of het open source was, maar dat ik wel documentatie had gevonden over het gebruik ervan. Vervolgens liet ik de officiële documentatie zien waarin staat hoe de API gebruikt kan worden.

**Reflectie (R)**  
Ik heb geleerd hoe ik relevante onderwerpen kan opzoeken, een PowerPoint presentatie kan opbouwen en me kan voorbereiden met speaker notes. De volgende keer zal ik dezelfde aanpak hanteren, omdat de speaker notes me hielpen om gestructureerd te presenteren. Wel zal ik, de volgende keer, tijdens de voorbereiding meer nadenken over mogelijke vragen die gesteld kunnen worden, zodat ik daar beter op voorbereid ben.
</details>

[github issue waar ik weekly hacks heb bijgehouden](https://github.com/vsheo/Minor-AD-CS-blok-3/issues/23)  
[weekly hack 1](https://github.com/vsheo/Minor-AD-CS-blok-3/tree/main/road-to-young-profesional/weekly-hack-w1)  
[weekly hack 2](https://github.com/vsheo/Minor-AD-CS-blok-3/tree/main/road-to-young-profesional/weekly-hack-w3)  
[weekly hack 3 - deze gepresenteerd](https://github.com/vsheo/Minor-AD-CS-blok-3/tree/main/road-to-young-profesional/weekly-hack-w5)  
[weekly hack 4](https://github.com/vsheo/Minor-AD-CS-blok-3/tree/main/road-to-young-profesional/weekly-hack-w6)  

[INCOMPLEET] weekly hacks pdf files uploaden in portflow

---

### 4.3.3 Documenteert op professionele wijze en bespreekt voortgang met belanghebbenden.

#### Hoofdbewijslast: Documentatie bijhouden voor Arkaive
<details>
<summary>STARR</summary>

**Situatie (S)**  
Voor mijn eigen project Arkaive werkte ik onregelmatig, omdat mijn aandacht voornamelijk bij mijn cybersecurity minor lag. Hierdoor was het belangrijk om goed bij te houden hoe het project was opgezet.

**Taak (T)**  
Ik wilde voorkomen dat ik op een gegeven moment veel moest documenteren en alles opnieuw moest uitzoeken hoe het precies werkte. Daarom koos ik ervoor om de documentatie vanaf het begin bij te houden.

**Actie (A)**  
Ik maakte gelijk een docs folder aan in de repository. Het eerste dat erin kwam was een workflow voor de frontend. Daarna voegde ik documentatie toe over de GitHub issue templates en waarvoor elke template bedoeld is. Naarmate het project groeide hield ik de docs up-to-date, zoals documentatie over hoe de database in Supabase werkt en hoe de eigen API, fastAPI, in een tweede repository de data ophaalt en verstuurt naar de frontend.

- [docs folder](https://github.com/vsheo/Arkaive/tree/main/docs)
  - [docs overzicht](https://github.com/vsheo/Arkaive/blob/main/docs/docs-overview.md)
  - [Project Structure - Frontend](https://github.com/vsheo/Arkaive/blob/main/docs/workflow/project-structure-frontend.md)
  - [Project Structure - Backend](https://github.com/vsheo/Arkaive/blob/main/docs/workflow/project-structure-backend.md)
  - [Database](https://github.com/vsheo/Arkaive/tree/main/docs/database)
    - <details>
      <summary>Databasemodel & Data schema</summary>

       [Datamodel](https://github.com/vsheo/Arkaive/blob/main/docs/database/datamodel.md)
      ![433-datamodel](https://github.com/user-attachments/assets/4ad64f37-3b8c-4f5f-8ca6-a09dfe348f79)  
       [Schema](https://github.com/vsheo/Arkaive/blob/main/docs/database/schema.md)  
      ![433-data-schema](https://github.com/user-attachments/assets/00218940-8e48-4da4-94b6-5cd3751efed0)  
      </details>
- [.github issue templates](https://github.com/vsheo/Arkaive/tree/main/.github/ISSUE_TEMPLATE)
  - <details>
      <summary>New issue maken</summary>

      ![433-new-issue-maken](https://github.com/user-attachments/assets/882f6a69-a9b1-4995-bfa5-23c4077d076c)
    </details>



**Resultaat (R)**  
Door de documentatie regelmatig bij te houden kan ik makkelijk teruglezen wat mijn eigen afspraken en werkwijze waren. Dit hielp me om consistentie te behouden in het project, ondanks dat ik er niet regelmatig aan werkte.

**Reflectie (R)**  
Ik heb geleerd dat documentatie goed bijhouden makkelijker is dan alles op het laatste moment verzamelen, wat ik voor een ander project wel moest doen (designing for recognition). Ook heb ik ontdekt dat documenteren eigenlijk al begint in de issues, want daar kan ik teruglezen wat ik gedaan heb en waarom. Als ik dat goed bijhoud, is het snel over te zetten naar officiële documentatie.

In issues bijhouden wat ik doe:  
[site map structure and data models](https://github.com/vsheo/Arkaive/issues/26)
<details>
<summary>screenshot versie: Datamodel issue volledig</summary>

![433-datamodel-issue-volledig](https://github.com/user-attachments/assets/87eefcca-7069-481e-88fc-625f3dd51b4d)
</details>

[Data model to SQL](https://github.com/vsheo/Arkaive/issues/27)
<details>
<summary>screenshot versie: Data schema issue volledig</summary>

![433-data-schema-issue-volledig](https://github.com/user-attachments/assets/75308eae-5803-4283-a330-f1a899f79bb0)
</details>


</details>

---

## Probleemoplossend vermogen

### 4.4.1 Analyseert een vraag, signaleert knelpunten, kiest onderbouwd oplossingsrichting en valideert resultaten.

#### Hoofdbewijslast: Windows gebruiker aanmaken via Python en Telegram bot
<details>
<summary>STARR</summary>

**Situatie (S)**  
Tijdens mijn cybersecurity minor kreeg ik de opdracht om een Python script te schrijven dat automatisch een Windows-gebruiker aanmaakt en dit te koppelen aan de Telegram bot die ik samen met mijn teamgenoot bouwde.

**Taak (T)**  
Mijn verantwoordelijkheid was om een werkende functie te schrijven waarmee via een slash command in Telegram een nieuwe Windows-gebruiker aangemaakt kon worden.

**Actie (A)**  
Ik begon met onderzoeken welke technieken beschikbaar waren om een Windows gebruiker aan te maken. Ik koos voor PowerShell via de bestaande `run_powershell_command()` functie die ik al had geschreven. Tijdens het uitproberen stuitte ik op twee knelpunten:

1. Een nieuw aangemaakte gebruiker verscheen niet in het inlogscherm totdat ik ontdekte dat de gebruiker aan een groep toegevoegd moest worden via `Add-LocalGroupMember`.
2. Omdat ik `run_powershell_command()` drie keer aanriep voor het instellen van het wachtwoord, aanmaken van de gebruiker en toevoegen aan een groep, werden drie aparte terminals geopend. Hierdoor kon het wachtwoord niet doorgegeven worden aan de volgende stap.

Ik loste dit op door de drie PowerShell commands te chainen met `;`, zodat ze als één command in één terminal werden uitgevoerd.

<details>
<summary>Uitgeschreven issue</summary>

![441-uitgeschreven-issue](https://github.com/user-attachments/assets/a8fac75d-e32c-4335-98f9-0bae165c2536)
</details>

**Resultaat (R)**  
De functie werkte volledig via de Telegram bot. Een gebruiker kon via een slash command een nieuwe Windows-gebruiker aanmaken, inclusief wachtwoord en groepslidmaatschap. De functie werd afgetekend en goedgekeurd.

**Reflectie (R)**  
Ik heb geleerd dat het belangrijk is om stap voor stap te testen en knelpunten te documenteren, zodat je gericht naar een oplossing kunt zoeken. Het chaining principe voor PowerShell commands was voor mij nieuw, maar bleek een elegante oplossing voor het probleem van meerdere terminalvensters.

[volledige issue](https://github.com/vsheo/Minor-AD-CS-blok-3/issues/35)

</details>

#### Aanvullend bewijs: Issue templates als plan van aanpak voor Arkaive
<details>
<summary>STARR</summary>

**Situatie (S)**  
Voor mijn eigen project Arkaive werkte ik onregelmatig vanwege mijn cybersecurity minor. Hierdoor was het belangrijk dat ik bij het oppakken van een nieuw idee al goed had nagedacht over de aanpak.

**Taak (T)**  
Ik wilde issue templates schrijven die me dwingen vooruit te denken, zodat ik makkelijk kon terugkomen op mijn oude gedachten ook als ik een tijdje niet aan het project had gewerkt.

**Actie (A)**  
Ik schreef issue templates met velden zoals een user story, problem, desired solution, dependencies, acceptance criteria en taken. Hierdoor was ik op het moment dat ik een issue aanmaakte al veel verder aan het nadenken over hoe ik het zou uitwerken. Zo werkte ik bijvoorbeeld voor de CRUD endpoints al uit welke GET, POST, PUT en DELETE routes er nodig waren, welke dependencies er waren en aan welke criteria het moest voldoen voordat het als klaar werd beschouwd.

<details>
<summary>[Issue templates](https://github.com/vsheo/Arkaive/tree/main/.github/ISSUE_TEMPLATE)</summary>

![441-issue-temp-epic](https://github.com/user-attachments/assets/a1d0b250-93ec-4d71-a89e-eebac75ffba3)
![441-issue-temp-feedback](https://github.com/user-attachments/assets/e85e53aa-ad76-4579-9e65-56c39ea85e44)
![441-issue-temp-task](https://github.com/user-attachments/assets/c4e21b6f-d09c-48ab-aeca-f27b78bfc9fe)
![441-issue-temp-user-story](https://github.com/user-attachments/assets/10f9d867-df77-4aff-9a66-b815824fbe66)
![441-issue-temp-documentatie](https://github.com/user-attachments/assets/82b7ee16-38e3-4ec4-bc14-737af40ee55a)
</details>

<details>
<summary>[Uitgeschreven issue](https://github.com/vsheo/Arkaive-FastAPI/issues/2)</summary>

![441-uitgeschreven-issue](https://github.com/user-attachments/assets/49cfc042-1e93-4cdb-abf7-0895cd0010f2)
</details>

**Resultaat (R)**  
De templates leverden duidelijke issues op die me herinnerden aan wat ik precies wilde bouwen. Daarnaast hielpen de acceptance criteria me om te controleren of ik echt klaar was. Meerdere keren dacht ik dat ik klaar was, maar zag ik bij het nalezen nog één of twee punten die ik nog niet had afgerond.

**Reflectie (R)**  
Ik zal zeker doorgaan met het gebruiken van issue templates. Ik wil wel proberen om de templates korter te maken, omdat ik nu niet uitkijk naar het schrijven van een issue omdat ik weet dat het veel tijd zal kosten. 
</details>

#### Aanvullend bewijs
- [python telegram API](https://github.com/vsheo/Minor-AD-CS-blok-3/issues/21)
- [windows defender uitzetten](https://github.com/vsheo/Minor-AD-CS-blok-3/issues/20)

---

### 4.4.2 Schetst om gedachten en processen bespreekbaar te maken, abstracte begrippen over te brengen en de oplossingsrichting inzichtelijk te maken.

#### Hoofdbewijslast: Designs maken voor Arkaive
<details>
<summary>STARR</summary>

**Situatie (S)**  
Voor mijn eigen project Arkaive moest ik designs maken voordat ik kon beginnen met bouwen.

**Taak (T)**  
Het doel was om goede designs te maken die ik pixel perfect kon overzetten naar code.

**Actie (A)**  
Ik begon met schetsen op papier, daarna maakte ik lofi's en wireframes in Figma en als laatste hifi designs, ook in Figma. Tijdens de lofi en wireframes merkte ik dat ik moeite had met Figma, iets waar ik mezelf al vaker had voorgenomen om het te leren. Dit keer besloot ik sneller door te gaan naar de hifi fase en daar meer tijd aan te besteden, zodat ik Figma actief kon leren en toepassen tijdens het maken van de uiteindelijke designs. De hifi designs heb ik later ook gebruikt om Justus en Joost snel te laten begrijpen wat ik aan het bouwen was, voordat ik feedback vroeg op mijn database.

[Lofi schetsen github](https://github.com/vsheo/Arkaive/issues/13)
<details>
<summary>Lofi schetsen screenshot</summary>

![422-lofi-schetsen](https://github.com/user-attachments/assets/41d82ffc-47bd-4f53-8ddc-fc689cfda09a)
</details>

[Lofi wireframes github](https://github.com/vsheo/Arkaive/issues/19)
<details>
<summary>Lofi wireframes screenshot</summary>

![442-lofi-wireframes](https://github.com/user-attachments/assets/f5b4bf21-6f21-4399-afaa-bd1666bb8b97)
</details>

[Figma component design github](https://github.com/vsheo/Arkaive/issues/16)
<details>
<summary>Figma component design screenshot</summary>

![422-figma-component-design](https://github.com/user-attachments/assets/01fdffcd-1ce2-4bf3-becc-814c20bb7b71)
</details>

**Resultaat (R)**  
De uiteindelijke designs zien er veel beter uit dan designs die ik voor eerdere websites heb gemaakt. Ze zijn ook goed opgebouwd, waardoor ik ze makkelijk kan aanpassen en verschillende prototypes kan testen. Ik kan nu Figma gebruiken, maar ik merk dat ik moeite heb met het bedenken van ideeën en layouts voor het designen zelf en het zichtbaar maken van ideeën in designs.

**Reflectie (R)**  
Ik heb geleerd hoe ik Figma moet gebruiken, maar er is nog veel dat ik niet weet. Ik heb nu wel een goede basis om verder op te bouwen. Voortaan zal ik Figma regelmatiger gebruiken om mijn skils verder uit te bouwen en meer functionaliteiten ontdekken.

[Link naar figma](https://www.figma.com/design/qY60q86fxdFeRO5ZMdGyJt/Designs?node-id=0-1&t=3YxWAFeNNKYVjEm6-1)
</details>

---

### 4.4.3 Bedenkt en implementeert complexe frontend code en gebruikt daarbij de fundamentele principes van het web, API's, databases, tools en frameworks.

#### CSS @function: verbetering op eerdere code
<details>
<summary>STARR</summary>

**Situatie**  
Ik had eerder een CSS color generator gemaakt waarbij de kleuren op de elementen afhankelijk zijn van classes die je in HTML meegeeft. Nadat ik CSS @function ontdekte, probeerde ik die toe te passen op wat ik al had en te onderzoeken of ik de code verder kon verbeteren.

**Taak**  
Ik wilde mijn color generator refactoren om deze met @function te laten werken. Ik wist vooraf dat het kon, maar ik wilde onderzoeken of dit de code kwaliteit kon verbeteren en of het mogelijk was om fallbacks te schrijven.

**Actie**  
Ik heb eerst getest of fallbacks mogelijk zijn voor @functions in een box-shadow (CodePen). Eerst keek ik verkeerd naar dit probleem: ik probeerde fallbacks voor kleuren in de functie zelf toe te voegen, in plaats van fallbacks voor de functie zelf.

Daarna ben ik mijn oude code gaan verbeteren met functions. Gelijk zag ik dat de code met de function-variant veel beter leesbaar was.

**Resultaat**  
Ik ben erachter gekomen dat fallbacks voor functions mogelijk zijn: je schrijft de code zonder functions en voegt dan functions toe. Als je beide versies ondersteunt, resulteert dit in dubbele code.
Ik heb mijn kleurenpalette wel kunnen verbeteren. De code met @functions is aanzienlijk beter leesbaar en onderhoudbaarder geworden.

**Reflectie**  
Dit was voor mijn code een grote stap vooruit. In mijn vorige project werkte de oude versie prima, maar na verloop van tijd vond ik het steeds lastig om naar de HTML te gaan om een kleur aan te passen. Met de function-variant hoeft dat niet meer. Echter, omdat @functions nog zo nieuw zijn, zijn ze op dit moment niet echt bruikbaar vanwege het ontbreken van fallbacks voor oudere browsers. Ik kan dit wel opvangen, maar dan moet ik dubbele code schrijven: een versie zonder functions en een versie met functions.

Bewijs:  
[@function - box shadow](https://codepen.io/vrsh/pen/jEravNv)  
[color function - @function alternitive - clean](https://codepen.io/vrsh/pen/PwzEYvw)  
[box-shadow blog](https://github.com/vsheo/i-love-web/wiki/@function-%E2%80%90-box-shadow)


<details>
<summary>Code verschillen</summary>

**Oude versie:**
```HTML
<ul class="primary">
```
```CSS
ul {
	display: flex;
	flex-direction: row;
	gap: 1em;
	list-style-type: none;

	li:nth-of-type(2) div {
		background-color: var(--dark-2);
	}

	li:nth-of-type(3) div {
		background-color: var(--dark-1);
	}

	li:nth-of-type(4) div {
		background-color: var(--color);
		border: 1px solid red;
	}

	li:nth-of-type(5) div {
		background-color: var(--light-1);
	}

	li:nth-of-type(6) div {
		background-color: var(--light-2);
		/* border: 1px solid; */
	}
}
```

**Probleem:** De kleur is afhankelijk van de HTML class, het is niet goed terug te zien in CSS als kleur je gebruikt. en er kan maar 1 kleur class staan per HTML element.

**Nieuwe versie met CSS functions:**
```HTML
<article>
	<h2>Color variations with @function</h2>
	<img src="https://picsum.photos/200/200" alt="Dummy afbeelding">
</article>
```
```CSS
article {
	border: 2px solid --lightest(var(--neutral));
	box-shadow: 0 10px 50px --lighten(var(--primary));
	/* 	background-color: --lightest(var(--secondary)); */
	color: --darken(var(--secondary));
}
```

**Voordeel:** In de nieuwe versie hoeven color classes niet meer toegevoegd te worden. Alles staat in CSS, waardoor de code beter leesbaar en onderhoudbaarder is geworden.

</details>
</details>

#### Python telegram API
<details>
<summary>STARR</summary>

**Situatie (S)**  
Tijdens mijn cybersecurity minor kreeg ik een eindopdracht om virus te schrijven. De code moest via een Telegram bot aangeroepen kunnen worden en uitvoeren op de computer van het slachtoffer.

**Taak (T)**  
Mijn eerste doel was om de Telegram bot op te zetten, omdat deze de basis vormde waarop alle andere features (zoals webcam, screenshots en keylogging) gebouwd zouden worden.

**Actie (A)**  
Ik zocht eerst uit of ik de Discord of Telegram API moest gebruiken en koos voor Telegram omdat het makkelijker op te zetten was. Via de officiële documentatie en een blog vond ik een werkend voorbeeld dat ik eerst overnam om te controleren of het werkte. Daarna heb ik de code verbeterd door weg te halen wat ik niet nodig had en de code op te splitsen in main.py en functions.py. Daarnaast zette ik een virtual environment op en gebruikte ik een .env bestand om de API token veilig te houden.

**Resultaat (R)**  
Ik had een werkende Telegram bot die als basis diende voor alle features die we in de weken erna toevoegden. De opzet werd afgetekend met een voldoende.

**Reflectie (R)**  
Ik heb geleerd dat het handig is om eerst een werkend voorbeeld over te nemen en dat daarna stap voor stap te verbeteren. Daarnaast leerde ik dat het opzetten van een goede projectstructuur (venv, .env, code opsplitsen) vanaf het begin veel tijd bespaart als het project later groeit.

[issue waar ik hieraan heb gewerkt](https://github.com/vsheo/Minor-AD-CS-blok-3/issues/21)
</details>


---

## Lerend vermogen

### 4.5.1 Blijft op de hoogte van internationale ontwikkelingen in het vakgebied, omarmt verandering en maakt zelfstandig keuzes over eigen ontwikkeling.

#### Hoofdbewijslast: Full stack development uitproberen met Arkaive
<details>
<summary>STARR</summary>

**Situatie (S)**  
Voor mijn eigen project Arkaive besloot ik alles zelf te doen om te ervaren hoe het is om een full stack developer te zijn.

**Taak (T)**  
Ik wilde meer leren over wat een full stack developer allemaal moet kunnen doen, door het zelf uit te proberen in plaats van alleen theorie te lezen.

**Actie (A)**  
Ik heb zelf een database opgezet in Supabase, een custom API geschreven in FastAPI en zelf designs gemaakt in Figma. Daarnaast ben ik van plan om DevOps uit te proberen met Docker en Kubernetes, met als doel alles zelf te hosten op een Raspberry Pi.

[sveltekit repo opgzet](https://github.com/vsheo/Arkaive/issues/3)

[Supabase opgezet](https://github.com/vsheo/Arkaive/issues/21)

[FastAPI repo opgezet](https://github.com/vsheo/Arkaive-FastAPI/issues/1)

[figma file](https://www.figma.com/design/qY60q86fxdFeRO5ZMdGyJt/Designs?node-id=0-1&t=3YxWAFeNNKYVjEm6-1)


**Resultaat (R)**  
Ik heb meer geleerd over het opzetten van databases en het schrijven van een eigen API. Daarnaast heb ik ontdekt dat ik later in het werkveld liever als frontender wil werken, omdat er zoveel is dat een full stack developer moet kennen. In een werkomgeving wil ik bezig zijn met dingen waarvan ik vertrouw dat ik ze goed kan uitvoeren. In persoonlijke projecten wil ik echter wel doorgaan met het maken van full stack websites en apps.

**Reflectie (R)**  
Ik heb geleerd dat full stack development veel omvat en dat het waardevol is om te weten wat er achter de schermen gebeurt, ook als je je later specialiseert als frontender. Door dit zelf uit te proberen heb ik een beter beeld gekregen van mijn eigen interesses en sterktes.
</details>

---
iets over frontend op de hoogte blijven aanhalen
---

#### Aanvullend bewijs: Wekelijkse voorbereiding Weekly Hack presentaties
<details>
<summary>STARR</summary>

**Situatie (S)**  
Tijdens mijn cybersecurity minor was er wekelijks een "Weekly Hack" waarbij iedereen een presentatie moest voorbereiden. Op maandag werd willekeurig gekozen wie er die week mocht presenteren.

**Taak (T)**  
De opdracht was om elke week een presentatie voorbereid te hebben over een actueel cybersecurity onderwerp.

**Actie (A)**  
Ik zocht wekelijks een recent onderwerp op security.nl, zocht daar meer informatie over op en verwerkte dit in een presentatie. Deze weken werd ik niet gekozen om te presenteren, maar ik had de presentaties wel voorbereid.

**Resultaat (R)**  
Door wekelijks een onderwerp uit te zoeken leerde ik meer over cybersecurity aanvallen en bleef ik op de hoogte van actuele kwetsbaarheden.

**Reflectie (R)**  
Ik heb geleerd dat het belangrijk is om het cybersecurity nieuws actief te blijven volgen. Als er een kwetsbaarheid ontdekt wordt in een systeem of tool die je gebruikt, ben je dan direct op de hoogte en kun je snel actie ondernemen. 

[INCOMPLEET] weekly hacks pdfs ook hier uploaden
</details>

---

### 4.5.2 Maakt zelfstandig nieuwe materie eigen, gebruikt dit bij beroepstaken, deelt ervaring met belanghebbenden en leert van anderen.

#### Hoofdbewijslast: Nieuwe CSS features ontdekken en toepassen als accessibility feature
<details>
<summary>STARR</summary>

**Situatie (S)**  
Tijdens het verdiepen in CSS functions kwam ik terecht op `if()` in CSS, een nieuwe functie die bijna een jaar bestaat. Ik zag gelijk dat dit goed zou kunnen samenwerken met `@function` en zocht hier meer over op.

**Taak (T)**  
Ik wilde begrijpen wat de mogelijkheden waren van deze nieuwe CSS features en onderzoeken of ik ze kon toepassen in mijn eigen project, Arkaive.

**Actie (A)**  
Ik kwam terecht bij een artikel van Bram.us waarin hij `if()` gebruikte om het light/dark mode systeem van CSS uit te breiden. Standaard werkt `prefers-color-scheme` alleen voor kleuren, maar hij liet zien hoe je met `if()` ook andere CSS properties zoals `line-height` kunt laten meeveranderen. Ik heb dit nagemaakt in een CodePen om te begrijpen hoe het werkt.  
Omdat ik voor Arkaive al op zoek was naar een manier om meerdere kleurenpaletten te gebruiken, zag ik hierin een mogelijkheid. Uiteindelijk heb ik dit verder uitgewerkt tot een accessibility feature waarbij gebruikers het kleurenpalet kunnen aanpassen op basis van hun type kleurenblindheid.

**Resultaat (R)**  
Ik heb een werkende accessibility feature die gebruikers de mogelijkheid geeft om het kleurenpalet aan te passen aan hun type kleurenblindheid, gebouwd met nieuwe CSS features die ik zal proberen toe te passen in mijn Arkaive project.

**Reflectie (R)**  
Ik merk dat ik nu moeilijkere concepten in CSS begin te begrijpen. Het verbaast me hoe mensen dit kunnen bereiken met CSS, en het motiveert me om mezelf verder te verdiepen in deze manier van CSS schrijven. Ik ben nu bezig met hele nieuwe CSS features, waarvoor het moeilijk is om fallbacks te bedenken. 

codepen expiriment:  
[if() for color blindness](https://codepen.io/vrsh/pen/yyJPBea?editors=0100)  

blogs over if() gelezen:  
[Exploring what we can do with if()](https://css-tricks.com/poking-at-the-css-if-function-a-little-more-conditional-color-theming/)  
[CSS @function + CSS if()](https://www.bram.us/2025/02/18/css-at-function-and-css-if/)  
[css tricks blog - light and dark via if()](https://css-tricks.com/almanac/functions/l/light-dark/#light-dark-can-be-replicated-with-css-if-function)  

</details>

#### aanvullend bewijslast: Project board opzetten voor Arkaive
<details>
<summary>STARR</summary>

**Situatie (S)**  
Aan het begin van het blok wilde ik het projectboard voor Arkaive goed opzetten. Tijdens een eerdere teamepdracht, Designing for Recognition, had ik meerdere dingen ontdekt die ik anders wilde doen, maar niet kon aanpassen omdat het een teamopdracht was. Zo zag ik dat er meerdere labels op een issue werden gezet, zoals "Must have" en "Should have", terwijl maar één waarde per issue logisch is. Ook had ik te laat door wat iteraties waren, waardoor ik die niet had gebruikt om per sprint bij te houden wat er gedaan was.

**Taak (T)**  
Ik wilde het projectboard goed opzetten voordat ik ermee ging werken, zodat ik er daarna niet meer over hoefde na te denken en me volledig kon focussen op het project zelf.

**Actie (A)**  
Ik zocht uit wat elk veld in GitHub issues deed, zoals priority met de MoSCoW methode, size met de Fibonacci schaal voor Planning Poker, en iteraties voor sprints. Ook zocht ik uit hoe ik kon voorkomen dat issues in een "No status" kolom terechtkwamen door de standaard workflows aan te passen. Hierdoor ontdekte ik dat ik via de workflow "Pull request linked to issue" een issue automatisch naar de Review kolom kon verplaatsen zodra een PR werd aangemaakt, zonder GitHub Actions te gebruiken. Daarnaast ontdekte ik dat door bepaalde velden correct in te vullen GitHub automatisch een burndown chart kan genereren. Omdat ik vond dat dit nuttige informatie was voor medestudenten, schreef ik hier een blog over en deelde deze in Teams.

<details>
<summary>Arkaive projectboard</summary>

![452-arkaive-projectboard](https://github.com/user-attachments/assets/5c9f1e5b-10b4-46e7-b2c7-cb64ba706bdc)
</details>

**Resultaat (R)**  
Ik heb een goed opgezet projectboard waarmee ik gestructureerd kan werken. Issues worden automatisch in de juiste kolom geplaatst en ik kan per sprint bijhouden wat er gedaan is via iteraties. Daarnaast heb ik een blog geschreven waarin ik mijn aanpak voor het opzetten van een projectboard deel met medestudenten.

[Project Board Workflow blog](https://github.com/vsheo/i-love-web/wiki/Project-Board-Workflow) die ik heb gedeelt in teams

<details>
<summary>Projectboard blog</summary>

![452-projectboard-blog](https://github.com/user-attachments/assets/9751ae23-5ea2-4cb6-8885-ae2cb1599866)
</details>

**Reflectie (R)**  
Ik heb geleerd dat het loont om vooraf te investeren in een goede projectboard opzet. Door eerdere ervaringen bij Designing for Recognition wist ik al wat ik wilde verbeteren, en door dit gelijk toe te passen hoefde ik er later niet meer over na te denken.
</details>

#### Aanvullend bewijs: Figma zelfstandig leren en kennis delen met de squad

<details>
<summary>STARR</summary>

**Situatie (S)**  
Ik vond Figma altijd lastig omdat ik niet wist hoe ik het goed moest gebruiken. Vooral wanneer een design werd aangepast moest ik die wijziging overal handmatig doorvoeren.

**Taak (T)**  
Ik besloot zelfstandig meer over Figma te leren, zodat ik efficiënter kon werken met designs en minder tijd kwijt was aan handmatige aanpassingen.

**Actie (A)**  
Ik volgde een cursus op Udemy en ontdekte twee belangrijke functies. Ten eerste components, waarmee je een component aanmaakt en varianten ervan in je designs gebruikt. Als je de hoofdcomponent aanpast, veranderen alle varianten automatisch mee. Ten tweede auto layout, dat werkt als `display: flex` in CSS, waarmee je richting, padding, margins en gaps kunt instellen zonder elementen handmatig te slepen. Ik deelde deze kennis met de squad door een post te schrijven met uitleg, voorbeeldvideo's en links naar de officiële Figma documentatie.


<details>
<summary>Figma kennis delen</summary>

![452-figma-kennis-delen](https://github.com/user-attachments/assets/97171372-5803-4ace-b2b7-e1e2b0524879)
</details>

[de zelfde pots maar op github](https://github.com/vsheo/i-love-web/wiki/components-in-figma)

**Resultaat (R)**  
Ik kan nu efficiënter werken in Figma. Door components en auto layout te gebruiken hoef ik aanpassingen nog maar op één plek door te voeren in plaats van overal handmatig.

**Reflectie (R)**  
Ik heb geleerd dat zelfstandig een tool leren via een cursus een goede manier is om snel vooruitgang te boeken. Door de kennis daarna te delen met de squad kon ik anderen ook helpen efficiënter te werken in Figma.
</details>

---

### 4.5.3 Kent eigen capaciteiten en beperkingen, waardeert het vermogen van anderen, maakt dit bespreekbaar en schakelt zelfstandig hulp in waar nodig.

#### Hoofdbewijslast: Stappen zetten richting full stack development in sprint 19
<details>
<summary>STARR</summary>

**Situatie (S)**  
In sprint 19 werkte ik aan mijn eigen project Arkaive en mijn cybersecurity minor. Ik had altijd het idee dat full stack developer worden heel veel zou vereisen, maar door er beter naar te kijken leek het minder ver weg dan gedacht.

**Taak (T)**  
Ik wilde mezelf nieuwe dingen leren die me dichter bij een full stack developer brengen, met als doel het minimum te beheersen dat nodig is om een volledige full stack website te kunnen bouwen en deployen.

**Actie (A)**  
Op het gebied van backend leerde ik hoe ik een database opzet en een eigen API maak om data op te halen en door te sturen naar de frontend. Tijdens de cybersecurity minor leerde ik meer over netwerken, waardoor ik denk zelf een server te kunnen opzetten en websites te kunnen deployen. Daarnaast werkte ik opnieuw met Docker, dat ik in 2022 tijdens mijn cybersecurity HBO al had geleerd maar grotendeels vergeten was. Dit refreshde ik en wil ik gebruiken om mijn Arkaive project te hosten. Frontend beheerste ik al redelijk goed, waardoor ik me kon focussen op de ontbrekende onderdelen.

**Resultaat (R)**  
Ik heb concrete stappen gezet op het gebied van databases, API development, netwerken en Docker. Hoe meer ik bezig ben, hoe duidelijker het wordt wat een full stack developer moet kunnen. Mijn doel is nu om het minimum per onderdeel te beheersen en daarna in mijn project in de vorm van issues te verdiepen. Zo wil ik bijvoorbeeld een issue maken om mijn GET routes verder uit te werken, zodat de API niet per project opnieuw gebouwd hoeft te worden maar ook op andere databases toegepast kan worden.

**Reflectie (R)**  
Ik heb geleerd dat full stack development minder overweldigend is als je het opdeelt in kleine stukken en per onderdeel het minimum leert voordat je verdiept. Door stap voor stap te werken in plaats van alles tegelijk te willen leren, maak ik meer vooruitgang.

project repo's:  
- [Arkaive (frontend)](https://github.com/vsheo/Arkaive)
- [Arkaive-FastAPI](https://github.com/vsheo/Arkaive-FastAPI)
- [Supabase](https://supabase.com/dashboard/project/rkzefstpbxaxgnowfiqy)
</details>


Wat ik denk dat mij op dit apart zet van de andere studenten, is dat ik nu al bezig ben met wat ik na deze opleiding wil gaan doen en in welk gebied ik mezelf verder wil verdiepen. Tijdens mijn cybersecurity minor leerde ik weer werken met Python en Docker, en leerde ik over netwerken. Toen begon ik na te denken over wat ik eigenlijk nog miste om full stack developer te worden, en gaandeweg viel me op dat het minder ver weg was dan ik altijd had gedacht.

Dat was het moment waarop ik besloot mijn eigen project Arkaive uit te breiden naar een website die ik helemaal zelf zou inrichten en opzetten: zelf een database maken, API's schrijven, de frontend bouwen en Docker gebruiken om het hosten makkelijker te maken, en alles wat ik nog erbij zal komen. In plaats van alles tegelijk te verdiepen, zette ik zelfstandig gerichte stappen. Mijn doel was om eerst het minimum van al deze onderdelen te beheersen en iets werkends te creëren. Ik leerde een database op te zetten en een eigen API te bouwen om data naar de frontend te sturen. Tijdens mijn minor leerde ik over netwerken, die ik straks kan toepassen om een eigen server (een Raspberry Pi) met het internet te verbinden.

Door dit project ontdekte ik dat full stack developer minder overweldigend wordt zodra je het opknipt in kleine stukken en per onderdeel eerst het minimum leert. Hoewel ik besef dat een full stack developer veel skills moet beheersen, heb ik op dit moment alleen vertrouwen in mijn frontend skills. Door mijn Arkaive project wil ik meer vertrouwen opbouwen in mijn backend skills om uiteindelijk als full stack developer te kunnen werken.