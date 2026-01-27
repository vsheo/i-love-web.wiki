# Bewijslast
- [niveau matrix](https://niveaumatrix.fdnd.nl/)
- [user stories + planning](https://docs.google.com/document/d/108Pg6UWYMck9Yy7_mnb_iPttRg715DCzJ8K1rnexwKo/edit?tab=t.6m75rk8jr3gv)
- [sprint review 17](https://docs.google.com/document/d/1434IDpzRE0rNigCJOtbOvXu93MHiUILBZWm7ghJjEP8/edit?tab=t.0)
- [aprint review 16](https://docs.google.com/document/d/1xjgSgZ_JZCkW_AcdWanJNHKiIHTR1JBkjgMQiNmPwRs/edit?tab=t.0)
- [debriefing](https://docs.google.com/document/d/1MjURZ37yvF3CBHVY9ijfeNjlDgntT6P2fB14l2QXUXI/edit?tab=t.0#heading=h.n1lqstqt05at)
- [retrospect 14](https://docs.google.com/document/d/1bkGk4m6vnmvKXhOG74JfGW4z7a0unlv8yQs3iTzG3sk/edit?tab=t.0#heading=h.2b389rx4ybfo)
- [sprint review 13](https://docs.google.com/document/d/16YHfHRR1KZUtSo1DnBd9UUtTft9ifPG6e_3LImPG0Nk/edit?tab=t.0)
- [spiekbrief endterm S3 v1](https://github.com/vsheo/i-love-web/wiki/Spiekbrief-semester-3-endterm-v1)

## Methodisch handelen

### 3.1.1 Richt in overleg projecten in volgens de development-lifecycle.

> project board opschonen voor volgende team  
> moscow, user story  
> hoeveel grip je hebt op je werk

In sprint 18 was het nodig om een duidelijke planning te maken voor de taken rondom quality assurance na. Mijn taak was om samen met het team structuur te maken en vast te leggen wat er allemaal moest gebeuren. Ik heb meegewerkt aan het opstellen van een planning en deze uitgewerkt in een overzichtelijke to-do-lijst, voordat we het toevoegen aan de project board. Hierdoor had het team duidelijkheid over de aanpak en de vervolgstappen binnen het project.

- https://docs.google.com/document/d/108Pg6UWYMck9Yy7_mnb_iPttRg715DCzJ8K1rnexwKo/edit?tab=t.6m75rk8jr3gv
- [issue versie](https://github.com/fdnd-agency/designingforrecognition/issues/204)

In sprint 16 hadden we de eerste versie van al onze componenten afgerond en samengevoegd op de home en detailspagina’s. Mijn taak was om te beoordelen of de code klaar was om verder op door te bouwen. Ik zag dat dit een geschikt moment was om de code op te schonen voordat we nieuwe verbeteringen en enhancements zouden toevoegen. Daarom heb ik de bestaande code geanalyseerd, duplicaties samengevoegd volgens het DRY principe en de structuur verbeterd. Dit zorgde voor overzichtelijkere en beter onderhoudbare code, en ik heb geleerd dat tijdig opschonen latere problemen voorkomt.

- https://github.com/fdnd-agency/designingforrecognition/issues/93

In sprint 17 moest de filtercomponent van Inez nog werkend worden gemaakt. Omdat zij niet meer aan het project deelnam, heb ik in overleg met het team besloten deze taak over te nemen zodat de sprintdoelen behaald konden worden. Binnen de sprintplanning heb ik deze taak opgepakt en bewust een development-lifecycle doorlopen. Ik heb eerst de filterfunctionaliteit werkend gemaakt, waarna ik de HTML-structuur heb verbeterd en de bijbehorende CSS heb aangepast. Vervolgens heb ik de component getest en na feedback verwerkt te hebben de wijzigingen gepusht. Door deze iteratieve aanpak heb ik een bestaande component stapsgewijs verbeterd, wat resulteerde in een goed werkende en grondig geteste filtercomponent.

- filtercomponent: https://github.com/fdnd-agency/designingforrecognition/issues/58
- filter component testen: https://github.com/fdnd-agency/designingforrecognition/issues/147
- filter PR: https://github.com/fdnd-agency/designingforrecognition/pull/155

### 3.1.2 Combineert onderbouwd principes, standaarden en best-practices op het gebied van frontend design en development om een oplossing voor een opdrachtgever te realiseren.

> DRY, PE, hoe import en export je files, wit ruimte, regels per regel centreren text, contrast, contributing en verwijzen naar waar je die afspraken gebruikt

Binnen het project wilden we meer structuur aanbrengen in onze componentenbestanden. Mijn taak was om samen met het team een duidelijke en consistente indeling te bepalen. We hebben ervoor gekozen om onze component files in te richten volgens het Atomic Design-principe, waarbij atoms, molecules en organisms elk een eigen map kregen. Hierdoor werd de codebase overzichtelijker en gemakkelijker te onderhouden.

- [issue/user atomic design story](https://github.com/fdnd-agency/designingforrecognition/issues/122)
- [files](https://github.com/fdnd-agency/designingforrecognition/tree/dev/src/lib)
- [uitleg in docs/](https://github.com/fdnd-agency/designingforrecognition/blob/dev/docs/code-structure.md#components)

Om ervoor te zorgen dat onze code voldeed aan de FDND-codeconventies voor tekst, heb ik dit onderdeel zelfstandig opgepakt. Mijn taak was om uit te zoeken welke tekstconventies binnen FDND gelden en hoe deze toegepast moesten worden. Ik heb de verschillende conventies onderzocht en elke conventie omgezet in een apart issue, zodat ze gericht aangepakt konden worden. Hierdoor ontstond er duidelijk overzicht en konden verbeteringen gestructureerd worden doorgevoerd. Ik heb geleerd dat het opdelen van kwaliteitsrichtlijnen in concrete issues helpt om ze beter toe te passen.

- [rules for readable text](https://github.com/fdnd-agency/designingforrecognition/issues/106)
- [text alignment](https://github.com/fdnd-agency/designingforrecognition/issues/107)
- [modular scale for text](https://github.com/fdnd-agency/designingforrecognition/issues/108)

Om ervoor te zorgen dat iedereen op dezelfde manier met branches werkte, was het nodig om duidelijke afspraken vast te leggen. Mijn taak was om deze werkwijze te onderzoeken en begrijpelijk te documenteren. Ik heb de Git Flow-conventies bestudeerd en deze vervolgens vertaald naar een duidelijke uitleg met voorbeelden in het contributing-document. Hierdoor wist iedereen hoe we met branches moesten werken binnen het project.

- [git flow](https://github.com/fdnd-agency/designingforrecognition/blob/dev/CONTRIBUTING.md#git-flow)

**_Extra_**
Binnen het project werkten we met verschillende bestanden zoals layout.svelte, page.svelte, layout.server en page.server, wat voor onduidelijkheid kon zorgen. Mijn taak was om helder te maken hoe en wanneer deze bestanden gebruikt worden. Ik heb eerst onderzocht waarvoor elke file dient door de GitHub-repositories van docenten te bekijken en heb op basis daarvan een eigen uitleg opgesteld. Deze uitleg zorgde voor meer structuur en consistent gebruik van de bestanden binnen het team. Ik heb geleerd dat goed onderzoek en duidelijke uitleg bijdragen aan beter samenwerken.

- [uitleg in tech docs](https://github.com/fdnd-agency/designingforrecognition/blob/dev/docs/code-structure.md#layout-and-routing)
- [wat elke file doet](https://github.com/vsheo/your-tribe-for-life-profile-card/issues/21)
- [sveltekit structure](https://github.com/fdnd-agency/designingforrecognition/issues/19)

### 3.1.3 Houdt rekening met belangen van eindgebruikers, valideert door middel van testen en verwerkt testresultaten.

> alles wat testing is, gerichtheid op de gebruiker. contrast performance. pr daarin staat testen die je oppakt.  
> een verhaal hoe je test om rekening te houden voor de eind gebruiker

- final rappe test tijdens de laatste sprint heb ik voor quality assurance nog een keer rappe test gedaan maar dit keert op de final versie van de hele website
  - [Responsive](https://github.com/fdnd-agency/designingforrecognition/issues/176)
  - [Accessibility](https://github.com/fdnd-agency/designingforrecognition/issues/177)
  - [Performace](https://github.com/fdnd-agency/designingforrecognition/issues/178)
  - [Progressive Enhanced](https://github.com/fdnd-agency/designingforrecognition/issues/179)

Tijdens de laatste sprint heb ik voor quality assurance de definitieve versie van de website nog één keer grondig getest op responsiveness. Mijn taak was om te controleren of alles correct werkte voordat het project werd opgeleverd. Hoewel we responsiviteit al vaker hadden getest, heb ik dit keer bewust gekozen voor een andere aanpak door een online responsive testtool te gebruiken. Ik heb de live link ingevoerd en de website getest op verschillende devices. Dit gaf extra zekerheid over de kwaliteit van het eindresultaat en liet mij zien dat het combineren van testmethodes waardevol is.

- [responsive test issue](https://github.com/fdnd-agency/designingforrecognition/issues/176)

Tijdens de laatste sprint heb ik voor quality assurance de accessibility van de website getest. Tijdens het project hadden we vaker gezien dat we 100% scoorden op accessibility in Lighthouse en had ik ook meerdere keren tab- en screenreader-toegankelijkheid verbeterd. In sprint 18 heb ik daarom besloten om Axe DevTools te gebruiken om te controleren of deze tool andere of extra problemen zou tonen. Ik heb hiermee de website getest en vergeleken met de resultaten van Lighthouse en mijn eigen controles. Dit gaf extra inzicht in de toegankelijkheid en liet mij zien dat het gebruik van meerdere tools helpt om accessibility grondiger te beoordelen.

- [accessibility test issue](https://github.com/fdnd-agency/designingforrecognition/issues/177)
- [accessibility PR](https://github.com/fdnd-agency/designingforrecognition/pull/193)
- reduced motion in de PR

Tijdens de laatste sprint heb ik voor quality assurance de progressive enhancement van de website getest. Eerder had ik al getest op mijn eigen oudere devices en verschillende browsers op mijn laptop, maar voor een bredere dekking heb ik BrowserStack gebruikt. Ik heb eerst onderzocht welke devices, besturingssystemen en browsers het meest gebruikt worden en op basis daarvan testcombinaties gekozen. Vervolgens heb ik de website op deze combinaties getest en de gevonden problemen direct opgelost. Dit zorgde voor een beter ondersteunde eindversie van de website.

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

Tijdens sprint 16 hebben we samen een retrospect opgesteld en uitgevoerd om terug te kijken op hoe de vorige sprint was verlopen. Onze taak was om gezamenlijk door de oefeningen te gaan en te bespreken wat goed ging en wat we de volgende sprint beter konden doen. Ik heb actief meegedaan aan de reflectie en geholpen om verbeterpunten concreet te maken. De besproken punten zijn vastgelegd en vormden input voor de volgende sprint. Ik heb geleerd dat gezamenlijk reflecteren helpt om het teamproces continu te verbeteren.

- https://github.com/fdnd-agency/designingforrecognition/blob/dev/CONTRIBUTING.md#agreements-from-retrospective-sprint-16

Tijdens sprint 18 hebben we de retrospect gepland met de keuze om niet alleen terug te kijken op de vorige sprint, maar op het gehele project. Onze taak was om samen te reflecteren op het proces en ervaringen te delen. In plaats van verbeterpunten voor een volgende sprint hebben we tips en leerpunten opgesteld voor een volgend project. Dit zorgde voor waardevolle inzichten over wat goed werkte en wat we anders zouden aanpakken.

- [retro in de details tag](https://github.com/fdnd-agency/designingforrecognition/blob/dev/CONTRIBUTING.md#agreements-from-retrospective-sprint-18)

### 3.2.2 Draagt verantwoording voor eigen resultaten, benoemt teamresultaten en informeert belanghebbenden over de voortgang.

> taken optijd af. geven ebn verwerken van feedback

Voor de quality assurance op code en design hadden we afgesproken dat we beiden alle taken zouden uitvoeren. Mijn taak was om deze controles uit te voeren en bevindingen te verwerken. Omdat ik sneller klaar was, heb ik alle tests uitgevoerd, de feedback verwerkt en daarna een duidelijke samenvatting geplaatst in de issue. Hierdoor wist mijn team precies wat al gedaan was en wat nog openstond.

- [QA code & design](https://github.com/fdnd-agency/designingforrecognition/issues/165)

In het project werkten wij met pull requests om voortgang en resultaten te communiceren. In mijn pull requests gaf ik duidelijk aan welke aanpassingen ik had gedaan en waar ik feedback op wilde ontvangen. Ik lichtte de wijzigingen toe, vaak met before- en after-afbeeldingen of video’s wanneer dat nodig was, en stelde een gerichte feedbackvraag zodat het team snel en gericht kon reviewen. Na het ontvangen van feedback paste ik de code aan en merge­de ik de wijzigingen. Ik heb gemerkt dat duidelijke en consistente pull requests het reviewproces versnellen en zorgen voor betere en gerichtere feedback binnen het team.

- https://github.com/fdnd-agency/designingforrecognition/pull/156

> PR lijst

Tijdens de sprint 17 review kreeg ik feedback dat de ronde hoeken niet pasten bij de huisstijl en dat er te veel kleurvariaties werden gebruikt, wat grotendeels betrekking had op mijn component. Mijn taak was om deze feedback te analyseren en passende aanpassingen door te voeren. Nadat ik de ronde hoeken had verwijderd, heb ik met het team overlegd dat het inconsistent was om deze soms wel en soms niet te gebruiken. We hebben daarom besloten om de ronde hoeken overal te verwijderen, wat ik vervolgens heb doorgevoerd in een aparte issue.

- [feedback sprint review 17](https://github.com/fdnd-agency/designingforrecognition/issues/202#issuecomment-3795293551)

Nadat Inez uit de groep was gestapt, moesten haar openstaande taken en ontvangen feedback opnieuw verdeeld worden binnen het team. Onze taak was om deze werkzaamheden eerlijk en efficiënt op te pakken zodat het project geen vertraging opliep. We hebben samen besproken wie welke onderdelen zou overnemen, waarbij Mikiyas de hero section heeft opgepakt en ik verantwoordelijk werd voor de filters. Ik heb vervolgens de filtertaken en bijbehorende feedback verwerkt. Dit zorgde ervoor dat alle onderdelen alsnog werden afgerond en liet zien hoe belangrijk flexibiliteit binnen een team is.

- [hero section](https://github.com/fdnd-agency/designingforrecognition/issues/146)
- [filters](https://github.com/fdnd-agency/designingforrecognition/issues/48)

**_Etra_**

- PR feedback verwerkt
  - [spacing](https://github.com/fdnd-agency/designingforrecognition/pull/156#issuecomment-3754453361)
  - [readable text](https://github.com/fdnd-agency/designingforrecognition/pull/158#issuecomment-3754465770)

- PR feedback gegeven
  - [sponsor carousel](https://github.com/fdnd-agency/designingforrecognition/pull/128#issuecomment-3585398427)

- [Mikiyas geholpen met een merge conflict](https://github.com/fdnd-agency/designingforrecognition/pull/143)

- [feedback verwerkt door mikiyas en ik](https://github.com/fdnd-agency/designingforrecognition/issues/135)

### 3.2.3 Kan omgaan met diversiteit binnen teams en handelt respectvol naar anderen.

> mentor programma

Tijdens de online les was mijn taak om langs meerdere groepscalls te gaan om eerstejaars te ondersteunen bij code reviews. Omdat zij als groep meerdere studenten moesten reviewen, heb ik bewust gekozen om per groep eerst samen met één persoon een code review te doen. Op die manier konden zij zien hoe ik dit als tweedejaars aanpak, waar ik op let en hoe ik feedback verwoord in issues. Daarna heb ik hen de overige reviews zelfstandig laten uitvoeren voordat ik doorging naar het volgende groepje. Door mijn aanpak aan te passen aan hun niveau en hen stap voor stap mee te nemen, handelde ik respectvol en gaf ik hen meer inzicht en vertrouwen in het reviewproces.

- eerst samen feedback geven zodat daarna het zelf kunnen doen
  - https://github.com/Tjeerd-JW/the-startup-responsive-interactive-website/issues/8
  - https://github.com/Tjeerd-JW/the-startup-responsive-interactive-website/issues/7
  - https://github.com/Tjeerd-JW/the-startup-responsive-interactive-website/issues/10
  - https://github.com/Tjeerd-JW/the-startup-responsive-interactive-website/issues/11
  - https://github.com/Tjeerd-JW/the-startup-responsive-interactive-website/issues/2
- 1ste jaars geholpen Tijdens mentoren
  - [geholpen met JS tijdens online les dag](https://github.com/MathijsN/the-startup-responsive-interactive-website/blob/bec1f4af24b3f9c1ce10123320f20661f900f212/script.js#L84-L97C7)
  - [feedback op HTML en tips](https://github.com/ahlamad/fix-the-flow-interactive-website/issues/7#issuecomment-3614020079)

**_Extra_**
Mikiyas heeft een fulltime baan en is daardoor vaak pas later op de dag of alleen ’s avonds beschikbaar voor het project. Ik hield hier bewust rekening mee zodat de samenwerking voor iedereen prettig bleef. Door mijn planning aan te passen en ’s avonds samen met hem in de bibliotheek te werken, kon ik hem ondersteunen wanneer hij beschikbaar was. Op deze manier toonde ik begrip voor zijn situatie en werkritme. Dit zorgde voor een respectvolle samenwerking waarin we taken zonder goed konden afronden.

---

## Communiceren

### 3.3.1 Luistert, vat samen, verifieert en vraagt door tot een boodschap helder is.

> sprint review, contact met de opdracht gever en hoe je met die feedback omgaat

Tijdens de sprint review maakte ik aantekeningen, niet alleen van mijn eigen presentatie maar ook van die van medestudenten. Mijn taak was om belangrijke feedback en aandachtspunten vast te leggen. Tijdens het presenteren noteerde ik korte punten en deelde deze erna met de rest van de groep. Na de sprint review heb ik een korte samenvatting gemaakt van de punten die we gingen oppakken. Dit zorgde ervoor dat iedereen dezelfde informatie had en wist wat de vervolgstappen waren.

- [sprint review](https://github.com/fdnd-agency/designingforrecognition/issues/135)

**_Extra_**

Voor de sprint review heb ik een lijst gemaakt met wat ik wilde laten zien en welke vragen ik wilde stellen. Mijn taak was om de presentatie goed voor te bereiden en gericht feedback op te halen. Ik heb vooraf bepaald welke onderdelen belangrijk waren om te tonen en waar ik input op nodig had. Hiermee probeerde ik vooraf te zorgen dat de sprint review vlot verliep en kregen we gerichte feedback.

- [sprint review voorbereiding](https://docs.google.com/document/d/108Pg6UWYMck9Yy7_mnb_iPttRg715DCzJ8K1rnexwKo/edit?tab=t.go3e917bihtt)

**_Mischien niet_**

- PR feedback verwerken, samenvattenb wat ik heb veranderd uit de feedback en laten zien hoe het eerst was, en nu na de feedback verwerkt is
  - [PR spacing](https://github.com/fdnd-agency/designingforrecognition/pull/156#issuecomment-3744850414)
- [in PR doorvragen voor wat ik niet begrijp](https://github.com/fdnd-agency/designingforrecognition/pull/192#pullrequestreview-3678340111)

- [sprint review 16 google docs](https://docs.google.com/document/d/1xjgSgZ_JZCkW_AcdWanJNHKiIHTR1JBkjgMQiNmPwRs/edit?tab=t.0)
- [sprint review 17 google docs](https://docs.google.com/document/d/1434IDpzRE0rNigCJOtbOvXu93MHiUILBZWm7ghJjEP8/edit?tab=t.0)
- [sprint review 17 issue](https://github.com/fdnd-agency/designingforrecognition/issues/202)

### 3.3.2 Kan ontwerpkeuzes, eigen ideeën en producten overtuigend overbrengen aan belanghebbenden.

> technische docs  
> alles wat je hebt gepresenteerd tijdens de opleiding. mooiste, aan verschillende typen doelgroepen presenteren  
> sprint review voorbereiding  
> expert review hoe je daar hebt gepresenteerd

Aan het eind van het project heb ik technische documentatie geschreven voor onderdelen die lastiger te begrijpen zijn, zoals onze manier van kleuren definiëren en hoe remote functions werken. Mijn taak was om deze keuzes en werkwijzen duidelijk uit te leggen voor toekomstige teams. Ik heb beschreven hoe het werkt, hoe je het kunt gebruiken, wat de voordelen zijn en waarom wij hiervoor hebben gekozen. Hierdoor is de codebase beter te begrijpen en makkelijker over te nemen. Ik heb geleerd dat goede documentatie essentieel is voor de duurzaamheid van een project.

- [technische documentatie](https://github.com/fdnd-agency/designingforrecognition/blob/dev/docs/key-components.md)

In de README heb ik bij de design choices uitgelegd waarom wij hebben gekozen voor OKLCH en HSL in plaats van HEX. Mijn taak was om deze ontwerpkeuzes begrijpelijk en overtuigend over te brengen aan anderen die met het project verder werken. Ik heb de voordelen benoemd, zoals betere controle over contrast, consistentere kleuren en betere toegankelijkheid. Door deze keuzes goed te onderbouwen, kunnen belanghebbenden begrijpen waarom dit de beste oplossing was. 

- [readme design choices color](https://github.com/fdnd-agency/designingforrecognition/tree/dev#colors)

### 3.3.3 Documenteert op professionele wijze en bespreekt voortgang binnen het team.

> pull request maybe retrospect  
> commit messages, pull requests en issues  
> readme contibuting en hand over ook

Omdat dit de laatste sprint was, heb ik extra tijd besteed aan het op orde brengen van onze documentatie. Mijn taak was om het project goed overdraagbaar te maken voor een volgend team. Ik heb de README en contributing geüpdatet en daarnaast technische documentatie en een handover geschreven. Hierdoor kan het volgende team begrijpen wat we hebben gedaan, hoe het project werkt en hoe de code verder gebruikt kan worden. Ik heb geleerd dat een goede afronding en duidelijke documentatie net zo belangrijk zijn als de code zelf.

- [Quality assurance - Documentation](https://github.com/fdnd-agency/designingforrecognition/issues/164)

Om goede feedback te krijgen en duidelijk te maken wat er is veranderd in mijn branch, schrijf ik duidelijke pull requests. Mijn taak was om mijn werk overzichtelijk en professioneel te documenteren voor het team, zodat ze weten waarop zij moeten reviewen. Ik heb PR’s aangemaakt met een heldere beschrijving van de wijzigingen en expliciete reviewvragen. Hierdoor wist het team precies waar ze op moesten letten en konden we ze gerichte feedback geven.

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

Omdat we allemaal in verschillende componenten hadden gewerkt en de code was samengevoegd, wilde ik eerst zorgen dat de code opgeschoond en consistent was voordat we verdergingen met verbeteringen en enhancements. Mijn taak was om hiervoor een aanpak te bedenken en dit met het team af te stemmen. Ik heb een user story uitgewerkt en deze voorgesteld aan het team, waarna ik heb onderzocht hoe we een custom Prettier code formatter konden instellen. Ik heb de formatter zo ingericht dat we de code op dezelfde manier formatteren, bijvoorbeeld zonder trailing commas in JavaScript en met een langere regellengte zodat image- en picture-elementen op één regel blijven. Dit zorgde voor consistentere code en maakt de volgende refactor makkelijker.

- [format code](https://github.com/fdnd-agency/designingforrecognition/issues/88)
- in sub issues hoe ik prettier heb uitgezocht

**_Extra_**

Wanneer ik een probleem zag binnen het project, probeerde ik dit om te zetten naar een user story. Mijn taak was om dit probleem duidelijk en werkbaar te maken voor het team. Ik werkte de user story uit volgens de Definition of Ready en stelde deze daarna voor aan het team. Hierdoor konden we samen beslissen of en hoe we het probleem gingen oppakken. Ik heb geleerd dat goed uitgewerkte user stories met hulpbronnen en  stappenplannen helpen om problemen gestructureerd aan te pakken
user stories:

- [structured details page](https://github.com/fdnd-agency/designingforrecognition/issues/75)
- [element spacing](https://github.com/fdnd-agency/designingforrecognition/issues/126)

- onderzoek methode
  - [prettier formatter](https://github.com/fdnd-agency/designingforrecognition/issues/88?issue=fdnd-agency%7Cdesigningforrecognition%7C89)
  - [coding spike](https://github.com/fdnd-agency/designingforrecognition/issues/142)
  - [remote function](https://github.com/fdnd-agency/designingforrecognition/issues/58#issuecomment-3589140873)

### 3.4.2 Schetst om gedachten en processen te verkennen, abstracte begrippen over te brengen en de oplossingsrichting inzichtelijk te maken.

> schetsen en redigns zoeken coding spike issues en filter figma

Toen ik de filters werkend maakte met remote functions, moest ik de HTML aanpassen waardoor de bestaande CSS-layout niet meer klopte. Mijn taak was om een nieuwe layout te bedenken die goed werkte op verschillende schermformaten. Voordat ik de layout opnieuw bouwde, heb ik schetsen gemaakt om mogelijke oplossingsrichtingen te bedenken. Deze schetsen hielpen om daarna de layout te onderbouwen. Hierdoor kon ik gericht een responsieve en consistente layout uitwerken.

- [filter component breakdowns](https://github.com/fdnd-agency/designingforrecognition/issues/58#issuecomment-3664684065)

- tijdens morphological chart oefening heb ik inspiratie opgezeocht voor nieuwe project kaartjes en daarna redesigns gemaakt in figma
  - [project card redesign](https://github.com/fdnd-agency/designingforrecognition/issues/91)

**_Extra_**

- [coding spike schetsen](https://github.com/fdnd-agency/designingforrecognition/issues/136#issuecomment-3606359200)
- schetsen uit notebook

### 3.4.3 Bedenkt en implementeert complexe frontend code en gebruikt daarbij tools en frameworks.

> laat de meeste interesante code zien, laat zien waar je van alles met elkaar combineert. moet kunnen uitleggen  
> als gevraagd wordt voor iets soortgelijks

Voor het project heb ik de filters werkend gemaakt met remote functions, een nieuwe technologie binnen SvelteKit. Mijn taak was om verschillende onderdelen goed met elkaar te laten samenwerken. Ik heb data gefetcht, filterparameters uit een HTML-formulier opgehaald, deze op de server verwerkt in een .remote-file en de gefilterde lijst in een ander component opgehaaald en gebruikt. Met behulp van runes heb ik gezorgd dat nieuwe data correct werd ingeladen. Dit liet zien dat ik complexe technische onderdelen kan combineren tot één werkende oplossing.

- [filter remote function](https://github.com/fdnd-agency/designingforrecognition/issues/58#issuecomment-3589140873)
- [filter remote function remake](https://github.com/vsheo/i-love-web/wiki/Sveltekit-remote-functions)

**_Extra_**

- verbetering op CSS colors

---

## Lerend vermogen

### 3.5.1 Volgt aangeboden internationale ontwikkelingen in het vakgebied en maakt onder begeleiding keuzes over eigen ontwikkeling.

> codepen mini projects met link naar blog waar ik zelf test
> artiekelen noemen en zeggen wat je hebt meegenomen
> onder begeleiding, wat voor type frontender ben jij. na sem 4 moet je duidelijk antwoord op kunnen geven
> CSS weekly frontend focus blogs

Tijdens de Living Standards-opdracht mocht ik zelf een onderwerp binnen frontend development onderzoeken. Ik heb ervoor gekozen om mij te verdiepen in CSS functions. Ik heb onderzocht hoe deze functies werken, waarvoor ze gebruikt worden en welke voordelen ze bieden. Op basis van dit onderzoek heb ik een samenvatting geschreven en mijn bevindingen gedeeld. Hierdoor heb ik mijn kennis verdiept en geleerd hoe ik nieuwe technieken zelfstandig kan uitzoeken.
- [living stanbdards 16](https://github.com/vsheo/i-love-web/wiki/Living-standards-S16)
- [@function - box shadow experiment](https://codepen.io/vrsh/pen/jEravNv?editors=0100)
- [@function - voor dark mode text](https://codepen.io/vrsh/pen/RNRLzBK)
- [attributes en if() voor color blindness color palette](https://codepen.io/vrsh/pen/yyJPBea?editors=0100)
- [color() improvement](https://codepen.io/vrsh/pen/PwzEYvw?editors=1100)

### 3.5.2 Maakt aangeboden en zelf gevonden materie eigen, gebruikt dit bij leertaken, deelt ervaring binnen de tribe en leert van anderen.

> bij mentor programma issues met linkjes

Tijdens het project heb ik remote functions werkend gekregen en wilde deze kennis verder verdiepen en delen. Mijn taak was om de opgedane kennis eigen te maken en te controleren of ik deze goed begreep. Voordat ik een blog schreef, heb ik remote functions opnieuw opgebouwd in een leeg project om te verifiëren dat alles wat ik wilde beschrijven klopte. Daarna heb ik een blog geschreven en deze gedeeld met de tribe. Hierdoor heb ik mijn eigen kennis versterkt en mijn ervaring kunnen delen.

- [filter remote blog](https://github.com/vsheo/i-love-web/wiki/Sveltekit-remote-functions)

### 3.5.3 Kent eigen capaciteiten en beperkingen, waardeert het vermogen van anderen en maakt dit bespreekbaar.

> inschatten van je eigen niveau opzichte van alle andere studenten  
> waarmee ben ik bezeig wat doen anderen. wat kan ik dat andere niet kunnen. wat zet mij apart van anderen

***v1:***    
Na de CSS Color-workshop ben ik zelf verder gaan nadenken over hoe ik deze kennis praktisch kon toepassen binnen het project. Mijn taak was om de kleuren toe te voegen aan de CSS styleguide. Tijdens het uitwerken merkte ik dat er veel herhaalde code ontstond, wat mij aanzette om te zoeken naar een oplossing die niet alleen makkelijk te gebruiken was, maar ook voldeed aan het DRY-principe. Ik heb daarom onderzocht welke aanpak het meest schaalbaar en overzichtelijk was voor het team. Dit zorgde voor een beter gestructureerde en toekomstbestendige styleguide.

Ik merk dat ik vaak verder doordenk over waarom iets handig is en wat ik er precies mee kan. Op een gegeven moment vroeg ik mij af waarom we SvelteKit gebruikten, omdat de dingen die ik in sveltekit deed ook in Liquid gedaan kon worden. Door deze gedachte ben ik verder gaan verdiepen in geavanceerdere SvelteKit-concepten, zoals remote functions.

In het eerste schooljaar moesten we bij elke sprint opnieuw met het schrijven van code. ik vond dat juist goed omdat ik mijn oude code vaak slordig vond en het moeilijk vond om eruit te halen wat ik zocht. Elke keer dat ik opnieuw begon, probeerde ik mijn CSS anders op te zetten.  
In het begin nestte ik helemaal niet. Daarna ging ik juist alles nesten, waarbij de HTML-DOM-structuur volledig terug te zien was in de CSS. Vervolgens ben ik gaan onderzoeken wanneer nesten echt handig is. Uiteindelijk kwam ik tot de mnethode die ik nu nogsteeds gebruik, een container in HTML te nesten in CSS.  
Bijvoorbeeld: als ik een ul heb(de container), dan nest ik in de CSS alles wat zich binnen die ul bevindt, zoals de li en de elementen binnen de li. Wanneer een container verantwoordelijk is voor de layout van andere elementen, nest ik daar alle child-elementen onder.


***vs:***  
Wat zet mij apart

Verder denken over toepasbaarheid

Ik merk dat ik mij onderscheid doordat ik niet alleen leer hoe iets werkt, maar vooral nadenk waarom en hoe het binnen een project kan toepassen. Na de CSS Color workshop heb ik actief gezocht naar een manier om deze kennis praktisch toe te passen in de CSS styleguide. Daarbij viel mij op dat er veel herhaalde code ontstond, wat mij aanzette om te zoeken naar een schaalbare en DRY oplossing. Dit laat zien dat mijn kracht ligt in het herkennen van structuur- en onderhoudsproblemen en het verbeteren van bestaande oplossingen voor het hele team.

Kritisch kijken naar technische keuzes

Ik vraag mezelf vaker af waarom we dingen op een bepaalde manier doen. Zo vroeg ik me af waarom we SvelteKit gebruiken. Aan het begin van het tweede schooljaar had ik door dat wat ik nu in sveltekit doe kan ik ook in Liquid doen. Daarom wilde ik beter begrijpen waarom voor SvelteKit gekozen is. Door me hierin te verdiepen, kwam ik uiteindelijk terecht bij meer geavanceerde SvelteKit-concepten, zoals remote functions.

Leren van eerdere ervaringen

In het eerste schooljaar moesten we bij elke sprint opnieuw beginnen met coderen. In eerste instantie had ik hier weinig motivatie voor, maar ik besloot dit toch te doen en merkte dat het juist een kans was om hetzelfde probleem telkens op een andere manier op te lossen en mijn code opnieuw te structureren. Hierdoor werd ik mij bewust van een beperking in mijn eerdere manier van werken, namelijk dat mijn code vaak onoverzichtelijk werd. Door te experimenteren met verschillende CSS-structuren, van helemaal niet nesten, tot alles nesten, en uiteindelijk bewust nesten op containerniveau, heb ik mijn werkwijze stap voor stap verbeterd. tot nu toe gebruiik ikog steeds dezelfde manier van CSS schrijven
