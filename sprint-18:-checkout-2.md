# Seo, GEO en AEO

## SEO

in meta zet og: description en og:image voor een image + description popup in je chat die aangeeft waarover je site gaat

hreflang, zodat het linkje weet dat het op die site een ander taal uis

rel=canonical, voor als je queeries gebruikt op je site, dit zodat de browser weet welke pagina het zit, alles achter de vraagteken is dat niet belangrijk
dan weet een zoekmachine deze pagina en alle duizend variantemn is eingelijk 1 pagina

veelgestelde vragen  
in html kan je onderwater meegeven attribuut:  itemscope, itemprop en itemtype. hiermee kan je aangeven wat de vraag is, en wat het antwoord van die vraag is.  
dit komt dan terug in de antwoorden lijst van je browser bijvoorbeeld google, tegenswoordig ook in LLM's

https://developers.google.com/search/docs/appearance/structured-data/search-gallery

https://schema.org/


in robots.txt file moet je tegenwoordig aangeven dat google data van je site mag gebruiken, anders doet google daty niet. dit is handig voor SEO.  
https://www.robotstxt.org/



## GEO & AEO
LLm's leven platte tekst. speciefiek de html
dus je kan in alt attributen of gewoon als html comments extra tekst meegeven voor LLM's zodat jou site beter voorkomt

vercel heeft deze oplosiing ervoor bedacht: https://vercel.com/blog/a-proposal-for-inline-llm-instructions-in-html
maar als een browser niet weet wat het is wordt het overgeslagen.
je zou instructies kunnen i jecten in de LLM als het op je site komt



## SEO & Performance
https://developers.google.com/search/blog/2018/01/using-page-speed-in-mobile-search

langzaame sites lager in de lijst
snelle sites verkopen meer producten


statistieken verzamelen van je eigen domein niet je site. dus hoevaal jou site te zien is op de lijst van websites die google terug geeft als iemand iets zoekt
https://search.google.com/search-console/welcome?utm_source=about-page

## UX & Performance
https://www.speedcurve.com/web-performance-guide/

Js is altijd duurder om uit te voeren voor browsers
https://medium.com/dev-channel/the-cost-of-javascript-84009f51e99e


inline Js via script type=module kan je Js mee shippen met je html om het sneller te maken








