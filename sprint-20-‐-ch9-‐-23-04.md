[inhoudsopgave sprint 20](https://github.com/vsheo/i-love-web/wiki/sprint-20-checkouts)

daily standup
- alle staticshe images worden ingeladen al picture element, die avif, webp en jpeg formaten vanzelf aanmaakt mbn sveltekit enhanced:img. hierdoor heb je de image maar 1 keer in de code base, de rest wordt gegenereerd. daarna heb ik een picture component gemaakt om het zelfde te doen met images vanuit directus. die werkt al. maar ik probeer ze nu samen te maken tot 1 component, die overal gebruikt kan worden. ipv op 1 manier voor satische images en een ander voor directus images.
- vandaag ga ik eerst de spritn review voorbereiding afmaken. die is er groten deels al. ik ga alleen nog voorbeelden zoeken die we aan de opdrachtgever kunnen laten zien
- ik heb geen problemen en zit nergens mee vast

---

de [sprint review voorbereiding](https://docs.google.com/document/d/1jHTMuGEUtjaJFxBmaFEcumMiy0w1ZdTMJsASfCEYqBE/edit?tab=t.l511mp4vspl3) is af ( wat de frontenders gaan presenteren/ aanhalen)

---

## Sprint Review – Samenvatting

De sprint review ging goed. We hebben de problemen duidelijk laten zien en uitgelegd waar we tegenaan liepen tijdens het verbeteren van de issues uit de RAPPE tests

We hebben aangegeven dat het lastig werken is met de huidige codebase, omdat deze door meerdere developers is geschreven die allemaal hun eigen stijl hebben gebruikt. Daardoor is de structuur niet consistent en zit er veel dubbele code in. Dit maakt het verbeteren van de website tijdrovend en onnodig ingewikkeld.

Ook hebben we benoemd dat dit in de toekomst problemen kan geven: nieuwe teams zullen moeite hebben om het project op te pakken en het toevoegen van nieuwe features zal waarschijnlijk meer tijd kosten dan nodig is.

We hebben de opdrachtgever drie opties voorgelegd. Hij gaf aan dat hij het een goed idee vindt om te focussen op het verbeteren van de RAPPE-issues en daarna refactoring.  
Vooral dat refactoren vond hij erg belangrijk, dus daar gaan we ons de komende sprint ook op richten.

Na de sprint review hebben Sidney en ik nog overlegd. We hebben de RAPPE-verbeteringen opgesplitst in:
- bugs die we voor de refactoring oppakken
- en bugs die beter pas na de refactoring gedaan kunnen worden

Daarnaast hebben we nagedacht over hoe we de refactoring gaan aanpakken.  
Het idee is om eerst de website in de browser te analyseren welke onderdelen eigenlijk dezelfde componenten zouden moeten zijn. Als we dat voor de hele site in kaart hebben gebracht, gaan we pas de code in. Vervolgens maken we nieuwe componenten en gebruiken we alleen wat nodig is (copy-paste waar logisch), zodat we het gestructureerd en schoon opbouwen.

De opdrachtgever gaf ook aan dat er eerstejaars studenten aan dit project hebben gewerkt. Hij vroeg of we willen kijken of zij al dingen hebben gemaakt die we kunnen hergebruiken, om dubbel werk te voorkomen. Dit nemen we mee in de komende sprint.

