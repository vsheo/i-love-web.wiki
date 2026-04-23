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

---

## terug koppeling

Beste Erwin en Mariëtte,
Hierbij sturen wij de terugkoppeling van de sprint review van vandaag.
1. Feedbackpunten en nieuwe wensen
Naar aanleiding van de demo zijn de volgende wensen en aandachtspunten naar voren gekomen:
Directus-login en offline halen website:
De opdrachtgevers geven aan hier graag zo snel mogelijk actie op te zien. Dit punt wordt besproken met Joost.
Url van de website:
De URL van de website dient gewijzigd te worden naar [https://www.deassociatedegree.nl/.](https://www.deassociatedegree.nl/) Dit punt dient ook zo snel mogelijk besproken te worden met Joost.
Vervanging huidige website:
De opdrachtgevers willen voor de softlaunch de huidige website vervangen door de ADconnect-website. Daarbij is het van belang dat de nieuwe site technisch op orde is en in lijn is met de huidige website.
Lijst met opleidingen:
De huidige weergave van de opleidingenlijst schiet tekort. Gezien het feit dat er meer dan 100+ opleidingen zijn, is een verbeterde implementatie van de lijst noodzakelijk.
Content-beheer en softlaunch:
De opdrachtgevers geven aan dat het voor de softlaunch essentieel is dat pagina-inhoud aanpasbaar is vanuit het beheerpaneel. Er is aangegeven dat dit in de huidige staat van het project vrijwel niet realiseerbaar is met de beschikbare resources. Dit punt wordt nader besproken binnen het team.
Video-implementatie:
Voor de integratie van video's op de website wordt gebruikgemaakt van Directus. De verdere uitwerking hiervan wordt eveneens besproken met het team.
2. Technische prioriteiten
Naar aanleiding van de bespreking binnen het team zijn de volgende technische prioriteiten vastgesteld:
Front-end:
Het front-end team heeft een analyse gemaakt van de technische knelpunten in de huidige codebase en een voorstel gedaan voor de aanpak van de komende periode. De opdrachtgever hebben bevestigd dat het refactoren van de bestaande codebase prioriteit heeft boven de ontwikkeling van nieuwe front-end functionaliteiten. Verder dient de samenwerking met de eerstejaars studenten voortgezet te worden, met aandacht voor consistentie in de codebase en het eventueel waarborgen van de opgeleverde kwaliteit.
Back-end (sprint 6):
Voor de komende sprint richt het back-end team zich op het rechttrekken van de LADO's in het adminpaneel en het toevoegen van de mogelijkheid om opleidingen en sectorale adviescolleges aan te maken. Indien er extra tijd beschikbaar is, wordt de mogelijkheid om video's toe te voegen aan de website geïmplementeerd.
CMD:
Het CMD-team werkt aan het ontwerpsysteem en onderzoekt mogelijke verbeteringen aan de website om de gebruiksvriendelijkheid te verhogen.
3. Afspraken
De kwestie rondom de Directus-login en het offline halen van de website wordt besproken met Joost.
De samenwerking met de eerstejaars studenten wordt voortgezet, met als doel een consistente codebase te waarborgen.
De URL van de website dient bij een softlaunch gewijzigd te worden naar [https://www.deassociatedegree.nl/.](https://www.deassociatedegree.nl/)
De bevindingen omtrent video-implementatie en pagina-beheer worden besproken binnen het team en als daar tijd voor over is geïmplementeerd in de komende sprint.
Het refactoren van de codebase wordt opgepakt als prioriteit in de komende sprints, conform de wens van de opdrachtgevers.
Mocht er iets ontbreken of niet correct zijn verwoord, dan horen wij dat graag.
Met vriendelijke groet,
Team ADConnect
