Corner-shape

[corner-shape](https://css-tricks.com/what-can-we-actually-do-with-corner-shape/)
is een CSS-property die samenwerkt met border-radius. Zonder border-radius heeft corner-shape geen effect.

[mdn documentatie](https://developer.mozilla.org/en-US/docs/Web/CSS/corner-shape)

Net als bij border-radius kun je per hoek een andere waarde instellen:
`corner-shape: notch round notch round;`

De volgorde is (van links naar rechts):
- top-left
- top-right
- bottom-right
- bottom-left


Beschikbare vormen:
- round (default)
- bevel – alsof er een hoekje is afgesneden
- scoop – een omgekeerde cirkel
- notch – een vierkant stukje eruit
- squircle (hier zie ik niet echt vershil met de default)

Je kunt ook de `border-radius` aanpassen om de vorm van de corner-shape te veranderen.
bijvoorbeeld met:
- border-top-left-radius: 50px;
- border-top-right-radius: 48px 50%;
- border-bottom-left-radius: 16px;
- border-bottom-right-radius: 80px;
- border-radius: 16px 48px 48px 16px;
- border-radius: 25% 10%;


## Interactie & animatie
### Pseudo-elementen
Met `::before` en `::after` kan je extra lagen toevoegen aan hetzelfde element. Die pseudo-elementen kunnen hun eigen corner-shape krijgen, zodat je verschillende combinaties en creatieve vormen kunt maken.

<img width="452" height="344" alt="image" src="https://github.com/user-attachments/assets/251d3374-5528-4d6b-a9db-23720eeba491" />

## Border
Als een element een border heeft, volgt de border automatisch de vorm die door corner-shape.

<img width="385" height="156" alt="image" src="https://github.com/user-attachments/assets/021f13a2-5ce8-4bc2-85fa-c13c527652ea" />
<img width="409" height="287" alt="image" src="https://github.com/user-attachments/assets/72a4cff1-b4fb-4cfe-bc9a-72881d5d2201" />


### Je kan in een `:hover` en `:active` state de corners een andere corner-shape geven.
Op deze overgang kanje een transition toevoegen.

[2025-09-19 18-56-07.webm](https://github.com/user-attachments/assets/51411d7f-4151-483f-a30f-50621037dec3)

[2025-09-19 19-09-13.webm](https://github.com/user-attachments/assets/970e65b0-40ee-463d-bbf9-5483d6358795)


### Ook met @keyframes kun je de corner-shape animeren.
[2025-09-19 18-58-30.webm](https://github.com/user-attachments/assets/44331e22-e7d3-4a84-9954-d065028d07a7)

## breadcrumb menu
Dit is ook een handige manier om een breadcrumbs menu te maken.
Hiervoor heb ik een `ul`, waarbij elk `li` element (behalve het laatste) een bevel krijgt.

In elk li kan je een link plaatsen. De corner-shape met bevel vormt dan een pijltje dat naar de volgende link wijst.
<img width="1406" height="275" alt="image" src="https://github.com/user-attachments/assets/fd221ccf-0a15-4f0b-b9cd-152de38a9f08" />




## conclusie
Na ongeveer een uurtje te experimenteren merk ik dat corner-shape heel eenvoudig te leren is. Het is een super handig om elementen meer karakter te geven, en ik ga het zeker vaker gebruiken.

Voor nu zie ik deze toepassingen:
- Buttons een andere vorm geven, ipv mijn de standaard border-radius om de randen wat ronder te maken
- Aandacht trekken naar buttons door een keyframe animatie toe te passen die corner-shape laat veranderen.
 - mischien ook een loading state op de button plaatsen, nadat het geklikt wordt
- een active effect die de vorm van de button veranderd als de gebruiker erop klikt
- Breadcrumbs-menu’s mooier te maken.


## codepen
[link naar de codepen](https://codepen.io/vrsh/pen/bNEGMJO?editors=1100) waar ik dit alles getest heb
