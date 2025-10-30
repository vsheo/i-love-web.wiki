# Dag 1

## Tammy Everts
How fast is fast enough?
1.2 seconds?
[catherineJue.com/fast](https://www.catherinejue.com/fast)
giving content you wanted before it even renders, is a magical feeling

flip side: fast is pragmatic
make it fast enough to make improve metrics

if there is no ROI is that enough
pragmatic vs magical
pragmagical?
as small as posible

first ask who are trying to please?

A/B testing or multivariate testing
people who got the throtelled version during the test failed to come back as the other cohorts did

LCp conversiont rate = 6.2% correltated in 1s

perf plateu starts at 2.8s
1.1 s is the goal, but 2.8s is the threshold, dus niet langer dan dat
1.1s is niet voor alles, dat is gewoon van een site


good core web vital is a starting point not a finishline
ggogle threshold is not your threshold
 your doing your site a dis service when you try to get within google thresholds

google: 200ms is gooed, but matbe your site could be done in 50ms

your users
kara perniceusers can spend a long time on your site, you could think the users are engaging your site. but it could also mean the user is lost.


pragmatic is unuq to your site
magical is aiming for 100ms
pragmagical is in the middle
know eho yore trying to please
never stop monitoring
do usibility testing
always err on the side of creating an exper that isnt just enjoyiable




## Harry Roberts
performance consultant
How to think like a performance engineer
his ethos of how he takes on performance

he build obs.js to make your site faster

tools of the trade, everythin is free
- crux: chrome user experience report. lets you know how fast your site is.
- treo: graphical way of looking at the data that crux lacks. for early annayses of the sit, spy on other sites.
- dev tools
- webpagetest: old but the rules are still good, like hyper version of dev tools


the metrics that matter
- agree on what youre benchmarking
  - which number on which dashboard youre agreeing on
- recomended: core web vitals very ellagant, imperfect, most ellegand to measure performance
- how quickly can you see the page (lcp)
- iinteractive inp
- do things move cls

enabler metrics
- time to first byte: its a milestone timing
  - bad first byte website is bad
  - fast, wont notice
  - its a blackhole, because there are alot of thing to do to optimise this
- domcontentloaded
  - single page app, youll have to lean on crux
  - all your defferd JS is finished running
  - there is no good metric, in seconds, for this
  - good way for seeing app avaiboility and ointeractivity

the 75th percentile
- make the site fast for 75% of users
- 75% percentile is not ambicious, for BBC that would be 365 million users would not be happy
- aim for p95, 95% percentile

reliable, realistic, repeatable
build, structure test ans share outputs
test conditions
- 4 options: urls, device types, connection speed and
-  know which urls to test, depends on your site
  - some one unsubscribing, make those pages slower
- test appropiatly for device types, mobile/ desktop
- performace
  - lighthouse not accurate, is might be 7 times faster inreality
- most tools run too slowly
  - lighthouse runs slow 4g, devices in europe could can run 5g
- find a test result that comes close to where you want to be p75 p95
- webpagetest
  - run load of test at different connection speed, untill you get a test that match you audience, use that through the whole projedct as ..

most tools defauls are pessimistic, make it good for your audience

globally this matters if you make a website global
-  tweak geoprhic loacl and test using brazil testing speeds 

cold start scenarios
- over focus on the worst case scenario
- most tools have the poorest baseline
- but its not the most user would experience
- we test most paging with clear cache, but almost no user checks that box
- its better to measure the first ever visit
- 

test scenarios
p25 represents diverse scenarios


dev tools
- local storage
- session storage
- 

cookie banner
- any tool off the sghelf gives you a coockie banner, test sees the banner multiple times.
- in webpage test script pannel you can add a script to accept coockies, 

shopping cars
- once per day would check a empty checkout page
- in webpagetes only test the ceckout page if it has items inside
- eben this isnt worthwile, cause the custemer would land on the checkout page without going to the product page

realistic test is faster, this would be a user journy

his experience, time to first byte shot through the roof
this is back end problem not fronmt end.
tried to replicate that in testing, but nothing would replicat the same result
redirect on page
he went through the page like an actual user
and found the problem
test just paste url and test then
users go through redirects

single page apps
harder to test because webpage cant test spa properly,
youd have to test like a real user going through it,user journy
in phone screenshot of how to make a more relistic webpage test

design test that suits your context

https://csswizardry.com/services/







## Marcy Sutton Todd
accesibilty and performance
bit.ly/ally-perfnow2025

marcysutton.com/accessibility-and-performance

wat doet ze:
seniot front end engineer
testing accessibility, testing library, wonder blocks project

skeleton loaders
- gray scale placeholders to show whats the end wil be
accesibility trere, DOM maar voor accesibility, staat in de dev tools

in eentsx file heeft ze script geschreven met aria dat uitgelezen wordt.
de locale bepaald welke taal uitgelezen wordt

key wcag mobile web success criteria, voor goede mobile sites
van marcy opzoeken (dit is een deel)
- use of color
- bypass blockd
- keyboard
- link purpose
- no keybaord trap
- focus vidible

kthe keystroke-level model for user...  paper van 1980
- skip link
- forced to inactive widgets
- can you tab through a page
- can user find keyboard shortcuts


cybress otr jess for automated testing



## Michael Hladky
big data, zero JS
cross-browser virtual scrolling

render performance concepts
- border-box
- vivible-boundary: limit area
- screen viewport: where on the screen

CSS trigers optimise CSS
https://csstriggers.com/
https://css-triggers.com/

lab measurement in dev tool bij performance en record button. doe je interaction en stop record.

css property:
- contain
  - contain: layout; 
  - contain: paint; 
  - contain: size; 
- content

performance impact
- skip child nodes fomr layouting
- shield from outer layout

design impact
- layout relative to border-box

layout
to geuestimate kan je in dev recordfen en dan de page refreshen en kijken waar het paars is, dat kan je proberen te optimisen in css
- in dev tools bij performance de record button klikken en stoppen nadat je interactei klaar is
- laat paint weg in je record door width op 0 en overflow hidden en daarna recorden, dan neem je alleen layout op, alleen paars

Paint
- design impact: if you have something cut of, because you reduce the pain surface
- 

size not good performance impact, because you have to specify the height and width

short hand
contain: content; layout and paint
contain: layout paint size

content visibility supported in every browser easy to use
is native ... scrolling without JS

you put it on an element and it be be recognized if its on screen also height and with
track element, if its out of viewport you can remove css example

content-visibility; auto;
promises everything layout, paint and stict does
promises to detec nodes, and removes CSS when it goes off screen

contnent-visibility: auto
contain-intrinsic-size: strict



## Ines Akrap
google developer, sutainability, web performance specialist
WSG images
-  do we need images
- benefits
- reporting
- measuring impact
- can we put this into practise
  - she thinks we can
  - with progressive enhancement
  - perefers reduced motion, prefers-colo-scheme, data saving mode on, navigator.connection.downlink and battery API
- carbon aware: electricity maps provides carbon intensity

API that changes based on user conditions: Asustainable internet for all - issue 9 summer 2025  
van green web foundations
de kleuren varanders van de website, de api checkt de conditions van elektriciteit hoe schoon het is, de website is anders afhankelijk van dat




## Umar Hansa
interest in developer tooling
get familier with modern tooling
about diagnosing instead of fixing (debugging)

1 Lesser known tools
- insights plane in performance pannel (dev tools)
- timespan reports also in dev tools lighthouse
  - challenges, repeatibility, observability, continuity
  - met recorder kan je een set van user interactions opnemen, en dan kan je replay gebruiken om het opniew af te spelen
  - in performance panel kan je de set van interactions codify, om het na te doen, dit kan bv ook op github workflow
  - site wide throttle, maar indiv throttle op alleen fotn bv kan je zien als er daar problemen zijn
    - in de request conditions bij network in dev tools kan je ook kiezen voor 3g, 4g en 5g
    - voor nu alleen in canary

2 State of performance debugging with AI
uit de 5 step mile stap 4 en 5:
- tool calling IA
- Agentic AI

AI assistent pannel in dev tools
- explain the purpose, explain the slowness etc
- met links in answers

3 code suggestions in dev tools, moet je zelf aan zetten in setting

workspaces, in sources connect je dev tools naar je folders


4 playwright / devtools MCP server
devtools MCP
mcp.json file in VSCode vscode is dan de mcp server
umaar.com / @umaar on x / UmarHansa YT

first pass
- instruct a LLM to continually go to your website
  - every page journy user interaction
- instruct LLm  to dump findings to md file
  - elements selectors journey steps
-  ...

5 lighthouse timepsans
eerder codify en run in github workflows, maar je moet dat handmatig doen
- Feature File: foto in telefoon
  - laat een LLM de test uitvoeren als die user
  - highlevel overview van waar perf verbeterd kan worden
dit is automated lighthouse reports
zet het in een tool als lighthous  ci, dit is op github als open source project

6 automation github actions
automated user testing
dynamic perf prompts
- afhankelijk van de pull request laat de prompts aangepast daaraan zijn, zodat getest wordt wat gesubmit wordt
  - instruct wat getest moet worden, en geef aan wat gefaald moet worden

Umar gaat de prompts die hij gebruikt delen

in  github actions repost kan je aangeven waar het gesaved wordt




## Ethan Gardner
full stack engineer,
ethaangardner.com

soft skills gaps in egineers:
comm, teamwork, creativity& problem sloving, proj manage & organizatrion and documentation
these stay with you through your carreer

communication & teamwork
- dont say no, say not right now. the door stays open
- think like a marketer, executive, sales person etc
  - marketing opens new doors, performance keeps it open
- making your message heard: if you cant measure it, you cant improve it
  - measure: time on task, or user error rate
- get to know you questions
  - has there been friction working with engineers?

creativity & problem solving
- who are the competitors
- product competitors, make a report, show your CEO where they are ranked on the list
- people love when you solve problems for them / come with ideas


slow ads
ads can load for a long time omdat het soms 100 requests moet maken

Present a hypothesis
we believe that ...
so if we ...
we will see ...

voorbeeld ze haddeen partner A en B
A gaf minder per add B meer.
maar de respone van A blokeerde B waardoor minder geld binnen kwam van ads
oplossing cut A en mischien zoek andere partners

required reading: make numbers count

miliseconds takes millions, but dont make sense

team working agreement document
-  how to handle dissagreements
- parameter of the relationships
- expectations
- when to reavaluate

contributing.md files en how we work repo op github opzoeken

op zijn website blog
whar i do when im approached with a lighthouse score

books:
- get to the point, joe scharzberg
- lisa marshal, smart talk









