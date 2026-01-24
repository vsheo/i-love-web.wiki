# Bewijslast

## Methodisch handelen

### 3.1.1 Richt in overleg projecten in volgens de development-lifecycle.

> project board opschonen voor volgende team  
> moscow, user story  
> hoeveel grip je hebt op je werk

- sprint planning maken van sprint 18, met mikiyas samen overlegen, daarna todo in vulen met issues volgens prioriteren wat eerst moet en wat daarna
  - https://docs.google.com/document/d/108Pg6UWYMck9Yy7_mnb_iPttRg715DCzJ8K1rnexwKo/edit?tab=t.6m75rk8jr3gv

in sprint 16 hadden we de eerste versie van al onze componenten af, en samen gevoegd op de home en details pagina. ik zag dat dit een perfect moment was om onze code op te schonen voordat we verder gingen met verberign enenhancements

- https://github.com/fdnd-agency/designingforrecognition/issues/93

- sprint 17 de filter component van inez moest nog werkend gemaakt worden. maar inez was uit het project dus ik heb belsoten om die op te nemen. het was met html en css al gemaakt. dus heb eerst de filter werkend gekregen. toen ik daarmee bezig was had ik door dat het html aangepast moest worden en daardoor de CSS ook, ik heb toen besloten een nieuw schets te maken en bijna alle css opnieuw te schrijven,
  daarna heb ik het bgrondig getest
  - filtercomponent: https://github.com/fdnd-agency/designingforrecognition/issues/58
  - filter component testen: https://github.com/fdnd-agency/designingforrecognition/issues/147
  - filter PR: https://github.com/fdnd-agency/designingforrecognition/pull/155

### 3.1.2 Combineert onderbouwd principes, standaarden en best-practices op het gebied van frontend design en development om een oplossing voor een opdrachtgever te realiseren.

> DRY, PE, hoe import en export je files, wit ruimte, regels per regel centreren text, contrast, contributing en verwijzen naar waar je die afspraken gebruikt

- wij hebben onze componenten files in gericht volges Atomic design principe atoms voor ... molecules voor en organnsism voor ...
- [issue/user atomic design story](https://github.com/fdnd-agency/designingforrecognition/issues/122)
- [files](https://github.com/fdnd-agency/designingforrecognition/tree/dev/src/lib)
- [uitleg in docs/](https://github.com/fdnd-agency/designingforrecognition/blob/dev/docs/code-structure.md#components)

- om ervoor te zorgen dat onmze code voldoet aan de code conventies van FDND voor text heb ikeen issue aangemaakt waar we dat controleren eb gelijk verbetren
  - [rules for readable text](https://github.com/fdnd-agency/designingforrecognition/issues/106)
  - [text alignment](https://github.com/fdnd-agency/designingforrecognition/issues/107)
  - [modular scale for text](https://github.com/fdnd-agency/designingforrecognition/issues/108)

- wij gebruiken layout.svelte, page.svelte layout page.server en layout.server files. om duidelijk te maken hoe wij de verschillende files gebruiken heb ik hier uitgelg wat elke file doet
  - [uitleg in tech docs](https://github.com/fdnd-agency/designingforrecognition/blob/dev/docs/code-structure.md#layout-and-routing)

- zodat iedereen op dezelfde manier werkt met branches heb ik in contributing hier uitgelegd hoe we werken met branches 
  - [git flow](https://github.com/fdnd-agency/designingforrecognition/blob/dev/CONTRIBUTING.md#git-flow)

### 3.1.3 Houdt rekening met belangen van eindgebruikers, valideert door middel van testen en verwerkt testresultaten.

> alles wat testing is, gerichtheid op de gebruiker. contrast performance. pr daarin staat testen die je oppakt.  
> een verhaal hoe je test om rekening te houden voor de eind gebruiker

- final rappe test tijdens de laatste sprint heb ik voor quality assurance nog een keer rappe test gedaan maar dit keert op de final versie van de hele website
  - [Responsive](https://github.com/fdnd-agency/designingforrecognition/issues/176)
  - [Accessibility](https://github.com/fdnd-agency/designingforrecognition/issues/177)
  - [Performace](https://github.com/fdnd-agency/designingforrecognition/issues/178)
  - [Progressive Enhanced](https://github.com/fdnd-agency/designingforrecognition/issues/179)

- responsivenes hebben we vakert getest, dit keer zocht ik naar een ander manier om dat te doen, zo kwam ik op de responsivetesttool website terecht. hier kon ik de live link invullen en testen door op verschillende devices te klikken
  - [responsive test issue](https://github.com/fdnd-agency/designingforrecognition/issues/176)

- tijdens het project heb ik vaker gezeien dat we 100% kregen voor accesibility lighbthoudse tests. ik heb ok meerdere keren tab en screenreader accesibility probeert te verbeteren. in sprin t 18 heb ik besloten om axe devtools te gebruiken voor deze test ik wou weten als dit hetzelfde zou zijn of andere problemen zou laten zien die lighouthouse en ik zelf niet gevonden ahd
  - [accessibility test issue](https://github.com/fdnd-agency/designingforrecognition/issues/177)
  - [accessibility PR](https://github.com/fdnd-agency/designingforrecognition/pull/193)
  - reduced motion in de PR

- voor progressive enhancement heb ik browser stack gebruikt. ik heb eerst meest gebruikte devices/ os versies en meest gebruikte browser versies opgezocht, dan heb ik gekenen als de meest gebruikte browser versies gebruikt kunnen worden voor de devices
  - [browser stack PE tests](https://github.com/fdnd-agency/designingforrecognition/issues/179)

**_Rappe test per component_**

- [header](https://github.com/fdnd-agency/designingforrecognition/issues/154)
- [project card](https://github.com/fdnd-agency/designingforrecognition/issues/63)
- [about section](https://github.com/fdnd-agency/designingforrecognition/issues/71)
- [filter component](https://github.com/fdnd-agency/designingforrecognition/issues/147)
- hoe import en export je files
  - [componenten exporteren](https://github.com/fdnd-agency/designingforrecognition/blob/dev/src/lib/index.js)
  - [componenten importeren](https://github.com/fdnd-agency/designingforrecognition/blob/dev/src/routes/%2Bpage.svelte)

---

## Samenwerken

### 3.2.1 Organiseert samenwerking en signaleert verbeterpunten op gebied van efficiëntie en effectiviteit.

> campvuur en retrospect, inhoeverre je hebt gedacht over de manier van samen werken verbeteren

### 3.2.2 Draagt verantwoording voor eigen resultaten, benoemt teamresultaten en informeert belanghebbenden over de voortgang.

> taken optijd af. geven ebn verwerken van feedback

### 3.2.3 Kan omgaan met diversiteit binnen teams en handelt respectvol naar anderen.

> mentor programma

---

## Communiceren

### 3.3.1 Luistert, vat samen, verifieert en vraagt door tot een boodschap helder is.

> sprint review, contact met de opdracht gever en hoe je met die feedback omgaat

### 3.3.2 Kan ontwerpkeuzes, eigen ideeën en producten overtuigend overbrengen aan belanghebbenden.

> technische docs  
> alles wat je hebt gepresenteerd tijdens de opleiding. mooiste, aan verschillende typen doelgroepen presenteren  
> sprint review voorbereiding  
> expert review hoe je daar hebt gepresenteerd

### 3.3.3 Documenteert op professionele wijze en bespreekt voortgang binnen het team.

> pull request maybe retrospect  
> commit messages, pull requests en issues  
> readme contibuting en hand over ook

- dit was de laatste sprint dus ik heb tijd besteed om onze documentatie op orde te krijgen, ik heb de readme geupdate, contributing ook en dan de technische documentatie en handover geshreven zodat het volgend team weet hoe ze verdr kunnen met onze project en dat ze onze code kunnen begrijpen
  - https://github.com/fdnd-agency/designingforrecognition/issues/164

---

## Probleemoplossend vermogen

### 3.4.1 Analyseert een vraag, signaleert knelpunten en kiest onderbouwd een oplossingsrichting.

> user stories, filter component, coding spike  
> gaat om knel punten die je tegen komt. hoe je met de team contact op neemt en hoe je daarmee omgaat  
> je stappen plan die je standaard neemt  
> star reflectie

### 3.4.2 Schetst om gedachten en processen te verkennen, abstracte begrippen over te brengen en de oplossingsrichting inzichtelijk te maken.

> schetsen en redigns zoeken coding spike issues en filter figma

### 3.4.3 Bedenkt en implementeert complexe frontend code en gebruikt daarbij tools en frameworks.

> verbetering op CSS colors  
> laat de meeste interesante code zien, laat zien waar je van alles met elkaar combineert. moet kunnen uitleggen  
> als gevraagd wordt voor iets soortgelijks

---

## Lerend vermogen

### 3.5.1 Volgt aangeboden internationale ontwikkelingen in het vakgebied en maakt onder begeleiding keuzes over eigen ontwikkeling.

> codepen mini projects met link naar blog waar ik zelf test
> artiekelen noemen en zeggen wat je hebt meegenomen
> onder begeleiding, wat voor type frontender ben jij. na sem 4 moet je duidelijk antwoord op kunnen geven
> CSS weekly frontend focus blogs

### 3.5.2 Maakt aangeboden en zelf gevonden materie eigen, gebruikt dit bij leertaken, deelt ervaring binnen de tribe en leert van anderen.

> bij mentor programma issues met linkjes

### 3.5.3 Kent eigen capaciteiten en beperkingen, waardeert het vermogen van anderen en maakt dit bespreekbaar.

> inschatten van je eigen niveau opzichte van alle andere studenten  
> waarmee ben ik bezeig wat doen anderen. wat kan ik dat andere niet kunnen. wat zet mij apart van anderen
