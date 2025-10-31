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
@tunetheweb on most socials

loading=lazy
- cross browser avaible
- simple and works
- works on img but also iframes

fetchpriority=high
- gives hint to browser - this is high priority, fetch it earlier - add to lcp
- also can but in on link element, put it on link and img if its neccesary

scheduler.yield()
- its gives the browser time to breathe, and do something else

await globalThis.scheduler?.yield()
- not avaible every where, but is progressively enhanced


the extensible web Manifesto - github

APIs:
- service workers - workbox api - he doesnt like it
- web components Lit - doesnt get udes often
- indexedDb - idb

most people do npm install and never upgrade
- they get no bug fixes, upgrades etc


link rel=prefetch
chrome & firefox had ik for years
- rails/turbolinks
- quicklink
- instant.page

Speculation Rules API
lets you write rules in JSON
example pre fetch all links, and even say no to leave some out

eagerness setting
- immediate
- eager
- moderate
- conservative
met dit - prefetch link on hover prefetch

ttfb is main cost for slow lcp

you can even load a whole page on hover
the same code as before but with prerender - JS frameworks prerender

scalemates.com - aggresively added prerender

speculation rules are meant for document rules not spa's

speculation rules risks
- server loasd
- cdn costs
- client costs
- logout links - confusing to prefetch
- add to carst/ add to cart links
- stale content

prerender has all those risks and more
- client cost ++
- analytics
- ads
- alters client side state
- stale content++

https://csswizardry.com/2024/12/a-layered-approach-to-speculation-rules/

cost mitigations
- you only keep 3 in memory, if you hover another one the last one in the list gets removed
- cross origin iframes are not prerenderd
- save data , energy saver, low memory and background
- http code
- server side detection and rejection

prefetch less risky than prerender

measurement mitigations
- most rum previders

side effects miti
- exclude urls with where directive
- detect speculations

stale content
- clear site data: prefetchchache, prerendercache
- prerenderingchange event

prefetch: low risk low reward
prerender: high risk high reword
* because of JS*

prerender until script
- prefetch document
- start render
- pause render when scripts are encounterd
- script are not executed
- preload

vanaf 2026 prerender_until_script avaible

hover goed voor desktop, niet mobile

mobile viewport heuristics - moderate
- ready in chrome 138
- links worden prerenderd als je laan naar tekst kijkt met een link, (vb je leest iets)
- any anchor fully in viewport
- we wait 100ms 

eagerness levels  
prerender links die vaak geklikt worden door gebruikers

chrome heeft het, firefox heeft het nu ook, bugzilla werkt eraan. tegen perf.now() is het waarschijnlijk cross browser

check speculation rules
website sneller maken
- maak het sneller
- cheat en start eerder men loaden
- maak je website shittier zodat het sneller laad


##  Vinicius Dallacqua
teaching agents about performance insights


[perfAgent](https://agent.perflab.io/)
als een soort companion die je helpt on performance te verbeteren, maakt niet uit hoeveel je weet

[cursor ai](https://cursor.com/)

hij heeft [perflab](https://perflab.io/) gemaakt

solving perf with ai
- devtools

the trace file: from noise to signal

dev tools has different agent in different part that specialise in that part

mcp to connect agents with
- specialized - performance - insights


talk was iets over AI


## Rich Harris
fine grained everything
rich-harris.dev

ryansolid.bsky.social
- optimal perf is fine graind interactivity

astro is gefocused op andere problemen te fixen

rendering is een solved problem  
data niet

ssr is about performance and resillience nier seo

* useserver* & *use client* directive - react

.remote file tells svelte it only need to run on the server

valibot een validation api - type safety
zodat niemand slechte dingen probeer op je server

sveltekit inspector, die gelijk naar de code gaat in vscode


wat gelooft sveltekit team:
- components should manage their data
- async work should be coordinated
- data should be typed and validated
- it should be easy to use
- it should be fast

svelte support remote functions en async in components

sveltekit.dev/playground

$derived(await getPost(slug)) -> in component
slug komt uit dezelfde component





------------------------------------------------------------------------------------
[image & video api](https://imagekit.io/)

