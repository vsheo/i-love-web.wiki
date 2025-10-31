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



## Barry Pollard



##  Vinicius Dallacqua



## Rich Harris