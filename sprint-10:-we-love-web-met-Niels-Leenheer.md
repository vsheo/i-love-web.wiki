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




