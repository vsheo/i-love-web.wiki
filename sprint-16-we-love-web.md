# we love web met Trystian Offerman
staff Engineer @decathlon
talk over hij werken bij decathlon eruit ziet
werken met een design system, in een bedrijf producten maken
trystian.offerman@decathlon.com


upper funnel
- homepage
- search
- listpage
alles voor betalen

lower funnel
- authentication
- betalen
in loggen

team gesplitst per pagina/ onderdeel bijvoorbeeld een team voor
- navigatie
- producct page
- catalog
- SEO
- CMS team

product page team
- engineer manager & procuct manager
- daaronder: designers, content design en ux designe
- en nog 6 frontent engineers

nooit klaar omdat er altijd nieuwe dingen verzonnen worden, onderhoud 

the stack FE
next.js
TS
React
backend:
- node
- Java

alles in 1 repository
die elke dg deployed word naar alle landen


wat is een Design system?
1 centrale plaats waar de je design voor je bedrijf
maar ook code standaarden die gebruikt worden
voor consistent UI

hun design system  
[Vitamin Play](https://playvitamin.com/)

slogan:
experiences to move people through the wonder of sport

wat zit in hun design systeem
guilines
her bruikbare compo
modules
en templates

embedded design tokemn
multi platform
internationalisatie

accessibility complianmce
theming
modes

vitamin play foundation: styleguide van decathlon

foundation worden omgezet in design tokens
wat is een design token:
ipv hex color code zie je cobalt-500
design token komen ook in figma terug

design token worden gebruikt in foundations, de foundations worden gebruikt in website, email alle platformen
zodat het overal dezelfde look en feel heeft

met vitamin play web kan je in package json de assest, icons of componenten importeren via npm
`"@vtmn-play/assets": 0.11.1`

niet n design system:
page specific or flow specific UI
complete pages
highlly coupled to backend/domain logic


achitecture
figma voor desin too
dat gaat naar vitamin play core
van daaruit gaat het naar de vitamin play voor android, ios, web, in store schermen, checkout enz



