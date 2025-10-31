# dag 2

## Tim kadlec
nate koechley: presessionial frontend engineering
- our job comes down to giving users what they need

stuburn emphathy

monoculture
- fucosing in a single browser (implementing features, testing ,..)

localhost delusion
- testing on local machine, and it looks amazing
- in reality there are diff devices, connections etc
- testing in 1 browser is like only testing on localhost, you dont see how it works in reality

cross browser testing is an act of user advocacy

cloudflare: telescope - cross browser testing - github repo - open source

AI focuses on generation time over lifetime quality
- 154% increase in PR size
- 91% increse in PR review time
- 9% increase in bugs (only if something doesnt work, not considering, security, ...)
the machine operates on abstractin without accountability

Agentic web


## Andy Davies
scripts: download size doesnt relate to impact  
we use download size as a proxy of how good JS works on a browser  
runtime costs are hidden  

long tasks API: measures tasks that is longer than 50s  
Lo-AF: long animation frames - measures how long it takes to show a frame to a visitor/user
- from frame start to paintinfg starts - measured
- after dcomes time to presentation -> paint, commit, GPU, presented

loaf: start time, render start, style and latyout start, start time + duration

loaf occurs across the page lifecycle
usually at least 1 loaf before lcp
often 1 long frmae before DOM content loaded

measure loaf in RUM

loaf can go beyond 20.000 - the worst case he found - in the span of 1 hours - 85% of the time was spend on long frames

observe with an abserver in JS
entries are only created for visible tabs

the longest loaf =  maximun potential input delay

loaf can be used to meassure frame rates
60 frames per sec is smooth
met loaf kan je uitzoeken welke langer duren dan 60 fps kijken waar de oorzaak is

aggregate data ,.. roll up the data
wat slowed down de page;
- script
- als je Next gebruikt is het vaak een oorzaak waarom website traag is

LoAF gebruikt worden om debug slow interaction

use timestamps to map scripts to phases
geen aan wanneer welke script uitgevoerd moet worden


webperf-snippets: loaf
[LoAF Helpers: Advanced Debugging in DevTools](https://webperf-snippets.nucliweb.net/Interaction/Long-Animation-Frames)
op github

slides online


## Michal Mocny
werk aan chrome speed metrics
web perf timeline API

responsiveness of interactios & loading of performance

topic talk: interaction & (soft) navigations

talks gaat over view transitions op multi page sites
- same document navigations

performace observer
- event:
  - (eerst) de timeline - start and end of the enteraction everything within it
  - soft-navigation
  - new perf entry: interaction-contenful-paint

hard navigations (simplified): perv URL, de event -> nextr URL, de lcp. time orgin begint met de lcp
- dit is ook hoe inp werkt

voor pre render:
- time orgin begint eerder, bij de perv URL
- lcp begint dan bij activation start met tellen


soft navigations
- alleen wanneer de huidige .. af is. begint de v ...
routestart heet het begin van de soft lcp dan

async context for javascript op github - proposaol async context

bloomberg container-timing explainer op github



## Nadia makarevich
react rendering and performance
developerway - blog site

react server components (rsc), zegt dit te doen/ oplossen
- push more werkt to srver
- faster initial load


investigate 
client side rendering
when your browser request, de server responds with an empty page, only meta data
browser has to do alot of work

csr
- cheap
- easy
- SPA transitions
- unbeatable in terms of speed
downside performance
- cost of initial load
- depends on JS
- lcp, seo and social media will suffer

SSR
instead of sending a div and asking browser to render.
the server renders and sends static site
any react code starts with a enrty, like a tree hierarch, the one calls the next until you have a page

- no need to wait for JS anymore, LCP sneller
- browser moet nogsteeds alles downloaden
- maar de page is te zien voordat JS/react helemaal gedownload is
  - op dit moment kan je geen interactions doen

op dit moment is de data fetching nog steeds vanuit de browser
maar omdat we al op de server bezig zijn waarom doen we dat niet daar?

op de sever await for data als wat we in sem 2 hebben geleed alleen doet zij het in react
door dit te doen is de lcp wat langer dan alleen html op ssr doen. maar wanneer de lcp te zien is werkt alles gelijk (interacties)
de lcp is ietjes langer maar de interactive elements die werkend krijgen is veel sneller


next app router ssr with data fetching:
Next.js better with code splitting
JS load is delayed, css load much fatser
lcp is loaded fastest
there is a gap with 

reacts ships code in JS omfdat, ookals heb je alleen statisch HTMl het heeft JS nodig om naar de browser te gaan.

client side
- cant be async
cant fetch data in the body

sespence in react handles hoe je chukcs handled

next app router RSC with suspense -> best voor lcp, interactive components

CSr - brow krijgt empty shel brow download de data en rnderd daarna
Simple SSR - sneller lcp- gap: no interact net nadet de site op scherm is
ssr with data fetching - lcp iets sneller gap nog steed omdat het van JS afhangt

server components
- stay op server
- can be async, can fetch data en keep data op server
- pair with streaming, in theory this kan leiden nar ... . belangrijk de suspence component niet vergeten
zonder suspence zijn er geen chunck, waardoor alles als 1 gestuurd wordt, en dan zie je geen verschil/improvement

server components bundle size
- alleen zonder client components is er een grote reduce in down,oad size








## Barry Pollard



##  Vinicius Dallacqua



## Rich Harris