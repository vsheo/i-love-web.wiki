# Spiekbrief

- [1: Methodisch handelen](#1-Methodisch-handelen)
- [2: Samenwerken](#2-Samenwerken)
- [3: Communiceren](#3-Communiceren)
- [4: Probleemoplossend vermogen](#4-Probleemoplossend-vermogen)
- [5: Lerend vermogen](#5-Lerend-vermogen)


_**Gedragscriteria: Beschrijft wat je moet beheersen**_
- _**de titels zijn gedrags criteria**_

_**Indicatoren: Zijn duidelijke voorbeelden die aangeven dat je voldoet aan het gedragscriterium**_
- **wat onder de titels staat zijn indicatoren**

_**Principes: zijn richtlijnen die beschrijven wat belangrijk is**_

_**standaarden: geven aan hoe je die richtlijnen volgt**_





## 1: Methodisch handelen
### 2.1.1 Kiest binnen projecten passende fases van de development-lifecycle
- In deze pull request ben ik meerdere keren door integreren, testen en bouwen gegaan voordat ik mijn branch met main heb gemerged. Elke keer dat ik feedback kreeg, heb ik mijn code aangepast en opnieuw voor feedback gevraagd<br>
[sprint 11 carrousel issue](https://github.com/vsheo/pleasurable-ui/issues/80)<br>
[sprint 11 carrousel pull request](https://github.com/vsheo/pleasurable-ui/pull/84)<br>
- [htlm first index](https://github.com/vsheo/proof-of-concept/issues/14) > [one column index](https://github.com/vsheo/proof-of-concept/issues/23) > [fetch data index](https://github.com/vsheo/proof-of-concept/issues/5) > [mobile first to desktop](https://github.com/vsheo/proof-of-concept/issues/2)
<br>daarna:<br>
[html first detail](https://github.com/vsheo/proof-of-concept/issues/15) > [one column detail](https://github.com/vsheo/proof-of-concept/issues/24) > [fetch data detail](https://github.com/vsheo/proof-of-concept/issues/34) > [mobile first to desktop](https://github.com/vsheo/proof-of-concept/issues/33)<br>
html first is 1 cycle, one column is een tweede cycle,..


### 2.1.2 Combineert aangeboden principes en standaarden op het gebied van frontend design en development om een oplossing voor een opdrachtgever te realiseren.
- Progressive enhancement van de search<br>
Toen ik eerst de HTML schreef voor het 'HTML first-issue', had ik al nagedacht over de search functie. Daarom had ik deze meteen in een form met de method POST geplaatst.<br>
issue: [html first - index pagina](https://github.com/vsheo/proof-of-concept/issues/15)<br>
Wat later heb ik in een nieuw issue de search functie werkend gemaakt door de tekst uit search input naar de server te sturen en de resultaten daarna op de pagina weer te geven<br>
issue: [index search route](https://github.com/vsheo/proof-of-concept/issues/37)<br>
Tegen het eind van de sprint heb ik een view transition toegevoegd aan de search functie, zodat de pagina niet refreshed en de resultaten met een slide animatie naar boven schuiven wanneer er een search plaatsvindt<br>
https://github.com/vsheo/proof-of-concept/issues/44
- html first > one colum layout/mobile first > mobile first to desktop


### 2.1.3 Houdt in beginnende mate rekening met belangen van eindgebruikers, valideert door middel van testen en verwerkt testresultaten.
- ik heb hier een error pagina gemaakt die terug gaat naar de hoofdpagina of terug naar de vorige pagina.<br>
issue: [error pagina](https://github.com/vsheo/proof-of-concept/issues/11)
- Tijdens mijn keyboard test heb ik uitgevonden dat de details element open blijf als je met tab erdoorheen gaat, met JS zorg ik nu ervoor dat het sluit als je tab klikt wanneer je op het laaste element staat.<br>
issue: [keyboard test](https://github.com/vsheo/proof-of-concept/issues/51)
- door een user test ben ik erachter gekomen dat de gebruiker op de details pagina de mogelijkheid wilt om door te klikken naar de volgende evolutie van die pokemon, dit heb ik nu toegevoegd<br>
issue: [user test 2](https://github.com/vsheo/proof-of-concept/issues/42)



## 2: Samenwerken
### 2.2.1 Werkt in teams, vraagt begeleiding waar nodig en wijst teamleden op hun verantwoording.
- de eerste dag van de sprint hebben we samen besloten wat we gaan maken, issues gemaakt en assigned<br>
issue: [sprint planning](https://github.com/vsheo/pleasurable-ui/issues/2)



### 2.2.2 Draagt verantwoording voor eigen resultaten, geeft feedback aan teamleden en verwerkt ontvangen feedback.
- in deze pull request vraag ik voor feedback, en verwerk ik het gelijk<br>
pull request: [details where to find](https://github.com/vsheo/pleasurable-ui/pull/96)
- in deze pull request geef ik feedback op code van een teamlid, en ik geef ook een link/hulpmiddel voor een mogelijke oplossing<br>
pull request: [css toegevoed en kleine aanpassingen liquid](https://github.com/vsheo/pleasurable-ui/pull/48)



### 2.2.3 Identificeert diversiteit binnen teams en handelt respectvol naar anderen.



## 3: Communiceren
### 2.3.1 Luistert en vraagt door, neemt wat een ander zegt serieus.
- ik heb tijdens de briefing aantekeningen gemaakt, na de briefing heb ik mbv. mijn aantekeningen gelijk een debriefing geschreven<br>
[debriefing](https://github.com/vsheo/proof-of-concept/blob/main/bewijslast/PokeApp%20debriefing%20-%20individueel.pdf)


### 2.3.2 Kan ontwerpkeuzes, eigen ideeën en producten begrijpelijk overbrengen aan belanghebbenden.
- in mijn readme beschrijf ik alles dat op mijn website gedaan kan worden en ook hoe het gemaakt is.<br>



### 2.3.3 Documenteert op professionele wijze en houdt voortgang bij.
ik documenteer in mijn isses bij elke commit wat ik werkend heb gekregen, als het iets moeilijks was, of iets is dat ik niet vaak gebruik of zal gebruiken dan leg ik da ook uit hoe het werkt<br>
in deze issue heb ik een carrousel gemaakt en ook gedocumenteerd hoe het werkt<br>
issue: [prototypes - viresh - carrousel](https://github.com/vsheo/pleasurable-ui/issues/80)
issue: [visual response time](https://github.com/vsheo/user-experience-enhanced-website/issues/13)



## 4: Probleemoplossend vermogen
### 2.4.1 Analyseert een vraag, signaleert knelpunten en volgt de aangeboden oplossingsrichting.
Hier zag ik dat het lang zal duren voor de pagina om in te laden. daarom heb ik ervoor gekozen om alle data lokaal op te slaan zodat het daarna sneller kan inladen.
voordat ik hiermee begon heb ik proberen uit te werken hoe ik dit kan doen. ik heb ook aan Krijn en Justus gevraagd hoe ik dit zou kunnen doen. Nadat ik een plan had ben ik begonnen met coderen.
issue: [index fetch data](https://github.com/vsheo/proof-of-concept/issues/5)



### 2.4.2 Schetst om gedachten en processen te verkennen en abstracte begrippen over te brengen.
hier heb ik eerst in een schets helemaal uitgewerkt hoe mn carrousel zou moeten werken voordat ik begon met coderen
issue: [prototypes - viresh - carrousel](https://github.com/vsheo/pleasurable-ui/issues/80)



### 2.4.3 Bedenkt en implementeert complexere frontend code en gebruikt daarbij API's en databases.
Op mn index pagina heb ik de pokemon types die uit de database komen tot een liquid variable gemaakt.
in CSS heb ik voor elke type een kleur, hiervoor heb ik custom properties gemaakt, waar de naam van de custom property overeen komt met de naam van de type.
dus in de HTML voeg ik de naam van de type die uit de API komt toe aan de fill in de svg, zodat de kleuren overeen komen met de pokemon
github readme: [dynamische background colors](https://github.com/vsheo/proof-of-concept?tab=readme-ov-file#dynamische-background-colors)




## 5: Lerend vermogen
### 2.5.1 Volgt aangeboden internationale ontwikkelingen in het vakgebied.
- om mn telefoon heb ik een RSS reader app waar ik CSS ticks en code pen RSS feed volg

### 2.5.2 Maakt aangeboden en zelf gevonden materie eigen en gebruikt dit bij leertaken, deelt ervaring binnen de squad.
- in sprint 9 hadden we een client side fetch script gekregen. In sprint 12 heb ik deze om te werken voor een searchbar
readme: [client- side fetch - search](https://github.com/vsheo/proof-of-concept?tab=readme-ov-file#client-side-fetch---search)


### 2.5.3 Kent eigen capaciteiten en beperkingen, vergelijkt dit met het vermogen van anderen en maakt dit bespreekbaar.

-  [amber geholpen met herhalende code](https://github.com/ambersr/proof-of-concept/issues/10#event-18024621491)
- 



