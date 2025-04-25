niels leenheer website: https://nielsleenheer.com/

werkt bij een bedrijf die kassa systeems voor kapsalons maken

maar in basis is hij een web developor

informatica voor de helft
en kunst academie voor de helft

in zijn tijd werd het webmasters genoemd

zn eerste website

was een image met He-man

noscript tag

waarover hebben wij het vandaag:
HTML
geen javascript, wel noscript tag in html

kan je 2 noscript tags hebben

kan je een noscript tag stylen




als je een fout maakt in html dan werkt het gewoon resicliance
html is bedoeld voor iedereen, en mensen maken fouten

in javascript stopt het met werken


hij is begonnen mety broncpde van websites lezen

hij kijkt naar hoe anderenj het doen en dat probeerd hij na te doen
in basis denkt hij dat hij nog steeds een webmatser is geen front ender of web developer


tim was een webdeveloper in de jaren 80
hij wou het publiceren van informatie makkelijker maken
hij zocht een heel moeilijke oplossing voor een simple probleeem
'
hij wou een world wide web of knowledge maken

hij schreef een voorstel
information management A. proposal

hieruit is de world wide web onstaan


hij maakte een browser maar tegelijker tijd was het ook een editor.
dus hij kon website maken en bekijken

het concept van resiliance was hierin al aanwezig
dat conecpt had tim burners lee
the webdeveloper toen al bedacht

oude website die life staat
https://info.cern.ch/hypertext/WWW/TheProject.html

de websites van toen werken nog steeds op moderne browsers
waarom werkt dat
omdat browswers html elementen en attributes die ze niet herkennen negeren

browser negeert het zonder fout meldingen laten zien

in de dom komen deze elementen wel voor
maar het doet niks een beetje net als een div

als je browser noscript tag ziet dan negeert het deze tag

functie van noscript als de browser het niet ondersteund dan negeer alles wat erin staan.
het komt wel in de dom maar het is niet zichtbaar

dat is 1 van de basis principes van html het ondersteund oude en nieuwe dingen
backwards compatibility

mosiac browser ondersteund nogsteeds morderne browsers, maar zonder css en JS

als de basis van je website in JS is dan werkt het op oude browser zoals mosiac niet

framewordk hebben ook backwards compatibilty maar tot een bepaald moment


polyfills voor onbekende tags maken


blink tag
dat is een oude tag
big deal in de jaren 90
wordt nu niet meer ondersteund
deze tag was overral
bij deze trag hebben ze besloten niet meer te ondersteunen
dit zorgerde dat je tekst knippert
een van de weinige momenten waar backwards compatibility niet meer ondersteund wordt

 je dit namaken met met JS en CSS
om tekst wel te laten knipperen



marquee tag

laat tekst over het scherm lopen
dit wordt nog steeds in browsers ondersteund
1 van de weinige tags van 90 die nog steeds ondersteund wordt, maart het wordt niet meer gebruikt


wat maakt html resiliant
dat gebeurt tussen de html en dom
dat gebeurt wannerr de browser je html parsed en gebruikt een tokenizer  en een treebuilder
dat zorght ervoor dat html resiliant is


tokenizer
teken voor teken door html gaan en informatie eruit halen

<a href="#">
van links naar rechtt wordt dit letter voor letter gelezen
eerst <
daarna a
daarna spatie
daarna h
enzo


van token naar tree builder
er zijn 68 verschillende states waarmee dit rekening mee houd

als er een parse error state voorkomt dan gaat het gewoon naar de volgende state

dat betekent dat dit mag
<a<a<a>dit is een tag</a<a<a>
dit is een tag maar geen html tag
de browser zal dit gewoon renderen

zolang de eerste letter een ascii letter is maakt het njiet uit wat erachter staat


<a href="#">
een figure space tussen a en href zal ervoor zorgen dat het geen tag is
checvk als dit kklopt

zolang je tag met een notrmale letter begint ookal zijn er emojis erna
enm stylen met css



mhtml
van google dat is te herkennen met een emoji in de html tag

dit is een knop
<button>
niet dit
<my-button></mybutton>
of dit
<div class="my-button"></div>




de tree builde
maakt de dom tree
de tokenizer geneereed 3 dingen
de open tag de info en de closing tag

de tree builder maakrt ook nieuwe ontbrekende elementen aan
dingen die verplicht zijn in jou html

het maakt eerst de htmlhtml element
daarna de htmlheadelement
daasrna htmlbodyelement
en daarna htmlanchorelement

voor de browser maakt het niet uit als jde de html tag erbij zet, zoals hirboven maakt de browser dat zelf aan



fouten herstellen

de tree builder een html deel tegenkomt dat mniet goed genest is, dan lost hij dat op


in xhtml als er een fout is in html dan krijg je een fout meldimng.
daarom is xhtml er niet meer

verkeerde nest in html:
<b> 1 <i> 2 </b> 3 </i>
wat is resultaat?
de browser maakt een nieuwe i element aan
dus nu hebben we 2
het genereed extra elementen om de fout op te vangen.

als je een oude browser door html haalt dan zijn er fouten
https://info.cern.ch/hypertext/WWW/TheProject.html
maar de website komt nog steeds op beeld


hij wordt een beetje verdirieting als niemand meer een persoonlijke website heft.
hij haalt aan meeste mensen delen via facebook instagram of twitter
hij denkt dat webdevelopment te moeilijk is geworden
de meeste mensen zijn tegenwoordig afhankelijk van platform
deze mensen bapalen dus wat je ziet en wat acceptabel is


bruce lawson
world wide web, not
whealty western web

na 20 jaar heeft hij weer zijn eigen website online gezet
het werkt zelf op een browseerr uit 1997


een noscript tag in een noscript tag
de tweede is geen tag omdat alles tussen de eerste open en de laaste close behoort tot deze tag

je kan geen  noscript stylen
definitie van noscript is dat het niet gerenderd woerdt het enige html element dat niet doet

script tag in noscript werkt ook niet





