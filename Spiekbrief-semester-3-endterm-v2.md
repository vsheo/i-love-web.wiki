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

- retrospect 16 gemaakty en uitgevoerd, wat besproken is tijdens het gesprek heb ik toegevoegd aan contributing en daarna een lijst gemaakt van de verbetyer puntenb die we komende sprint zullen oppakken
  - https://github.com/fdnd-agency/designingforrecognition/blob/dev/CONTRIBUTING.md#agreements-from-retrospective-sprint-16

- restrospect 18 toen we deze gingen plannen hebben we besloten om deze niet alleen terug kijken naar vorig sprint maar naar het heel project, en ipv verbeter unten voor komende sprint, tips geven voor het volgend project
  - [retro in de details tag](https://github.com/fdnd-agency/designingforrecognition/blob/dev/CONTRIBUTING.md#agreements-from-retrospective-sprint-18)



### 3.2.2 Draagt verantwoording voor eigen resultaten, benoemt teamresultaten en informeert belanghebbenden over de voortgang.

> taken optijd af. geven ebn verwerken van feedback

- voor quality assurance over code en design hadden we besloten dat we beide alle taken zouden uitvoeren, ik was wat sneller, dus nadat ik alles had getest en verwerkt had heb ik een samenvatting gemaakt in de issue zodat mijn team wist wat ik al gedaa had
  - [QA code & design](https://github.com/fdnd-agency/designingforrecognition/issues/165)

- PR request waarin ik uitleg wat ik heb gedaan, met images van before en after en ook naar wat voor feedback ik vraag. daarna verwerk ik de feedback en als dat af is merge ik het
  - https://github.com/fdnd-agency/designingforrecognition/pull/156

- tijdens in sprint 17 tijdens de sprint review heb ik als feedback gekregen dat de ronde hoeken niet passen bij de huis stijl, en dat er teveel met de kleur variaties gebruikt wordt. dit was groten deels op mijn component. nadat ik de ronde hoeken weg had gehaald het ik met de team overlegd dat het inconsitent is om soms wel ronde hoeken te hebben en soms niet, dus hebben wij besloten om de ronde hoeken overal weg te halen dat heb ik gdaan in deze issue
  - [feedback opdrachtgever](https://github.com/fdnd-agency/designingforrecognition/issues/202#issuecomment-3795293551)

de taken van inez verdelen nadat ineze uit de groep was hebben we haar taken moeten verdelen, ook had zij feedback gekregen die verwerkt moest worden.
Mikiyas heeft de hero secrion opgepaskt, en ik heb de filters opgepakt.
  - [hero section](https://github.com/fdnd-agency/designingforrecognition/issues/146)
  - [filters](https://github.com/fdnd-agency/designingforrecognition/issues/48)

***Etra***
- PR feedback verwerkt
  - [spacing](https://github.com/fdnd-agency/designingforrecognition/pull/156#issuecomment-3754453361)
  - [readable text](https://github.com/fdnd-agency/designingforrecognition/pull/158#issuecomment-3754465770)

- PR feedback gegeven
  - [sponsor carousel](https://github.com/fdnd-agency/designingforrecognition/pull/128#issuecomment-3585398427)

- [Mikiyas geholpen met een merge conflict](https://github.com/fdnd-agency/designingforrecognition/pull/143)

- [feedback verwerkt door mikiyas en ik](https://github.com/fdnd-agency/designingforrecognition/issues/135)


### 3.2.3 Kan omgaan met diversiteit binnen teams en handelt respectvol naar anderen.
> mentor programma

- 1ste jaars geholpen Tijdens mentoren
  - [geholpen met JS tijdens online les dag](https://github.com/MathijsN/the-startup-responsive-interactive-website/blob/bec1f4af24b3f9c1ce10123320f20661f900f212/script.js#L84-L97C7)
  - [feedback op HTML en tips](https://github.com/ahlamad/fix-the-flow-interactive-website/issues/7#issuecomment-3614020079)
  - eerst samen feedback geven zodat daarna het zelf kunnen doen
    - https://github.com/Tjeerd-JW/the-startup-responsive-interactive-website/issues/8
    - https://github.com/Tjeerd-JW/the-startup-responsive-interactive-website/issues/7
    - https://github.com/Tjeerd-JW/the-startup-responsive-interactive-website/issues/10
    - https://github.com/Tjeerd-JW/the-startup-responsive-interactive-website/issues/11
    - https://github.com/Tjeerd-JW/the-startup-responsive-interactive-website/issues/2


- mikiyas heeft een full time job en wanneer hij wat later zijn later afmaakt of vergraagd wordt hou ik wel rekening daarmee
- ook is hij alleen savonds avaible dus ik probeer met hem dan in de bieb te zeitten en helpen
Door rekening te houden met zijn beschikbaarheid bleef de samenwerking prettig en konden we taken zonder frustratie afronden

---

## Communiceren

### 3.3.1 Luistert, vat samen, verifieert en vraagt door tot een boodschap helder is.

> sprint review, contact met de opdracht gever en hoe je met die feedback omgaat

- tijdens de sprint review maak ik aantekeningen niet alleen van mij maar ook van medestudenten die aan het presenteren zijn. tijdens het presenteren maak ik korte aan tekeningen die ik ook met derest van de groep deel.
na de sprint review maak ik een korte samen vatting van de punten die we gaan oppakken voordat we
  - [sprint review](https://github.com/fdnd-agency/designingforrecognition/issues/135)


- voor de sprint review heb ik een lijst gemaakt van wat ik wil laten zien en wat ik wil vragen/ weten
  - [sprint review voorbereiding](https://docs.google.com/document/d/108Pg6UWYMck9Yy7_mnb_iPttRg715DCzJ8K1rnexwKo/edit?tab=t.go3e917bihtt)

***Extra***
- PR feedback verwerken, samenvattenb wat ik heb veranderd uit de feedback en laten zien hoe het eerst was, en nu na de feedback verwerkt is
  - [PR spacing](https://github.com/fdnd-agency/designingforrecognition/pull/156#issuecomment-3744850414)
- [in PR doorvragen voor wat ik niet begrijp](https://github.com/fdnd-agency/designingforrecognition/pull/192#pullrequestreview-3678340111)


***Extra***
- [sprint review 16 google docs](https://docs.google.com/document/d/1xjgSgZ_JZCkW_AcdWanJNHKiIHTR1JBkjgMQiNmPwRs/edit?tab=t.0)
- [sprint review 17 google docs](https://docs.google.com/document/d/1434IDpzRE0rNigCJOtbOvXu93MHiUILBZWm7ghJjEP8/edit?tab=t.0)
- [sprint review 17 issue](https://github.com/fdnd-agency/designingforrecognition/issues/202)


### 3.3.2 Kan ontwerpkeuzes, eigen ideeën en producten overtuigend overbrengen aan belanghebbenden.

> technische docs  
> alles wat je hebt gepresenteerd tijdens de opleiding. mooiste, aan verschillende typen doelgroepen presenteren  
> sprint review voorbereiding  
> expert review hoe je daar hebt gepresenteerd

- aan het eind van het project heb ik de technische documentatie geschreven voor dingen die wat moeilijker te begrijpen zijn, zoals onze manier van kleuren definieren en hoe remote functions werken daarbij uitgelegd hoe het werkt hoe je het kan gebruiken en wat de voordelen zijn en waarom wij voor dit kozen. zo kunnen de volgende team beter begrijpen hoe onze code in elkaar zit zodat ze het verder kunnen gebruiken
  - [technische documentatie](https://github.com/fdnd-agency/designingforrecognition/blob/dev/docs/key-components.md)


- in de readme bij design choises heb ik uit gelegd waarom wij voor OKLCH en HSL kozen ipv HEX
  - [readme design choices color](https://github.com/fdnd-agency/designingforrecognition/tree/dev#colors)


### 3.3.3 Documenteert op professionele wijze en bespreekt voortgang binnen het team.

> pull request maybe retrospect  
> commit messages, pull requests en issues  
> readme contibuting en hand over ook

- dit was de laatste sprint dus ik heb tijd besteed om onze documentatie op orde te krijgen, ik heb de readme geupdate, contributing ook en dan de technische documentatie en handover geshreven zodat het volgend team weet hoe ze verdr kunnen met onze project en dat ze onze code kunnen begrijpen
  - [Quality assurance - Documentation](https://github.com/fdnd-agency/designingforrecognition/issues/164)

- om voor goede feedback te vragen en makkelijker aan te geven wat veranderd is in mijn brach Schrijf ik duidelijke Pull requests
  - PR met duidelijke beschrijving en review vragen
    - [spacing between elements](https://github.com/fdnd-agency/designingforrecognition/pull/156)
    - [design consistency](https://github.com/fdnd-agency/designingforrecognition/pull/198)
    - [accessibility improvements](https://github.com/fdnd-agency/designingforrecognition/pull/193)
    - [code quality](https://github.com/fdnd-agency/designingforrecognition/pull/189)



---

## Probleemoplossend vermogen

### 3.4.1 Analyseert een vraag, signaleert knelpunten en kiest onderbouwd een oplossingsrichting.

> user stories, filter component, coding spike  
> gaat om knel punten die je tegen komt. hoe je met de team contact op neemt en hoe je daarmee omgaat  
> je stappen plan die je standaard neemt  
> star reflectie

- we hadden allemaal in vershillende componenten gewerkt en code samengevoegd. voordat we verdergingen met verbeteringen en enhancements wou ik ervoor zorgen dan onze code opgeschoond en consistent is. daarom heb ik deze user story bedacht uitgewerkt en daarna voorgesteld aan de team. daarna ben ik gaan uitzoeken hoe ik een custom prettier code formatter kan instelled, zo9dat we makkelijker code precies op dezelfde manier formatten. maar ook om bijvoorbeeld om put comma weg te laten in JS of om de regel lengte lanbger te maken zodat images/picture elementen op 1 regel blijven ipv overgaat naar de volgende regel
  - [format code](https://github.com/fdnd-agency/designingforrecognition/issues/88)
  - in sub issues hoe ik prettier heb uitgezocht


***Extra***
- als ik een probleem zag probeer de in het om te zetten naar een user story, en die user story uit werken volgende de definitions of readfy, en daarna de user story voor te stellen aan de team
user stories:
  - [structured details page](https://github.com/fdnd-agency/designingforrecognition/issues/75)
  - [element spacing](https://github.com/fdnd-agency/designingforrecognition/issues/126)

- onderzoek methode
  - [prettier formatter](https://github.com/fdnd-agency/designingforrecognition/issues/88?issue=fdnd-agency%7Cdesigningforrecognition%7C89)
  - [coding spike](https://github.com/fdnd-agency/designingforrecognition/issues/142)
  - [remote function](https://github.com/fdnd-agency/designingforrecognition/issues/58#issuecomment-3589140873)



### 3.4.2 Schetst om gedachten en processen te verkennen, abstracte begrippen over te brengen en de oplossingsrichting inzichtelijk te maken.

> schetsen en redigns zoeken coding spike issues en filter figma

- toen ik de filters werkend probeerde te maken met remote functions heb ik de html moeten aan passe woordoor de layout in css niet meer goed was. voordat ik de layout opnieuw maakte heb ik nagedacht over veschillende scherm formaten en schatsen gemaakt
  - [filter component breakdowns](https://github.com/fdnd-agency/designingforrecognition/issues/58#issuecomment-3664684065)

- tijdens morphological chart oefening heb ik inspiratie opgezeocht voor nieuwe project kaartjes en daarna redesigns gemaakt in figma
  - [project card redesign](https://github.com/fdnd-agency/designingforrecognition/issues/91)

***Extra***
- [coding spike schetsen](https://github.com/fdnd-agency/designingforrecognition/issues/136#issuecomment-3606359200)
- schetsen uit notebook

### 3.4.3 Bedenkt en implementeert complexe frontend code en gebruikt daarbij tools en frameworks.
> laat de meeste interesante code zien, laat zien waar je van alles met elkaar combineert. moet kunnen uitleggen  
> als gevraagd wordt voor iets soortgelijks

ik heb de filters werkend gemaakt met remote functions een nieuwe sveltekit technologie. hiervoor heb ik het volgende met elkaar samen laten werken, data fetchen filter parameters ophalen uit een html form die. op de server een .remote file gebruiken om te filteren uit te voeren. de gefilterde lijst vanuit een ander component ophalen. en runes gebruiken om de nieuwe data in te laden
- [filter remote function](https://github.com/fdnd-agency/designingforrecognition/issues/58#issuecomment-3589140873)
- [filter remote function remake](https://github.com/vsheo/i-love-web/wiki/Sveltekit-remote-functions)

***Extra***
- verbetering op CSS colors

---

## Lerend vermogen

### 3.5.1 Volgt aangeboden internationale ontwikkelingen in het vakgebied en maakt onder begeleiding keuzes over eigen ontwikkeling.

> codepen mini projects met link naar blog waar ik zelf test
> artiekelen noemen en zeggen wat je hebt meegenomen
> onder begeleiding, wat voor type frontender ben jij. na sem 4 moet je duidelijk antwoord op kunnen geven
> CSS weekly frontend focus blogs



### 3.5.2 Maakt aangeboden en zelf gevonden materie eigen, gebruikt dit bij leertaken, deelt ervaring binnen de tribe en leert van anderen.

> bij mentor programma issues met linkjes

- ik heb een blog geschreven over remote functions en deze ook gedelt met de tribe
  - [filter remote blog](https://github.com/vsheo/i-love-web/wiki/Sveltekit-remote-functions)

### 3.5.3 Kent eigen capaciteiten en beperkingen, waardeert het vermogen van anderen en maakt dit bespreekbaar.

> inschatten van je eigen niveau opzichte van alle andere studenten  
> waarmee ben ik bezeig wat doen anderen. wat kan ik dat andere niet kunnen. wat zet mij apart van anderen

- ik denk zelf verder waarvoor kan dit handig zijn, bijvoorbeeld met we kregen CSS color workshop van koop, en ik zocht daarna voor een manier hoe ik dat kon toepassen, maar ook hoe het handig te gebruiken is. het zlfde met sveltekit, we kregen school basis mee in sprint 13 heel weinig maar ik was zelf op zoek naar hoe kan ik dit indelen, wat is handig ook vaan de team om tye gebruiken, hoe kan ik het verder schalern, waarvoor worde welke files gebruikt. en daarna zat ik vast met wat ik nu doe zou ik eingelijk ook in liquid kunnen doen, zo kwam ik bij meer geadvanceerde svelte concepten zoal remote functions

Ik merk dat ik sterk ben in het structureren van frontend-projecten en het zoeken naar schaalbare oplossingen. Tegelijk liep ik vast bij complexere architectuurkeuzes, zoals de vraag of functionaliteit ook in Liquid kon worden opgelost. Door dit bespreekbaar te maken en mij te verdiepen in geavanceerdere SvelteKit-concepten zoals remote functions, heb ik mijn grenzen verlegd en geleerd wanneer ik hulp of verdieping nodig heb