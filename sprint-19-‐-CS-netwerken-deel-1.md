# Packet Tracer (PT) - Complete Beginner Samenvatting

## 1. Wat is Packet Tracer?
- Een simulatieprogramma van Cisco om netwerken na te bouwen.  
- Je kunt apparaten plaatsen, verbinden, en testen zonder echte kabels.  
- Doel: leren hoe netwerken werken en hoe apparaten met elkaar communiceren.

## 2. Werkvelden
- **Logical view:** Alleen netwerkapparatuur zichtbaar, geen gebouwen of locaties.  
- **Physical view:** Apparatuur op echte locaties plaatsen (optioneel).  
- **Werkveld:** Het gebied waar je apparaten sleept en verbindt.  
- **Acties:** Apparaten verplaatsen, verwijderen, labels toevoegen.  
- **Inspect tool:** Bekijk apparaten en verbindingen zonder commando’s.  
- **Berichten testen:** Verstuur “pakketjes” van apparaat naar apparaat.  
- **Realtime vs Simulation:**  
  - Realtime = alles loopt direct.  
  - Simulation = volg pakketjes stap voor stap; handig om fouten te ontdekken.  
- **Scenario’s:** Verschillende testomgevingen naast elkaar draaien.

## 3. Apparaten en hun rol
| Apparaat | Functie | Extra uitleg |
|-----------|---------|--------------|
| **PC / Laptop** | Eindapparaat | Stuurt en ontvangt data |
| **Switch** | Verbindt apparaten in een netwerk | Werkt op MAC-adressen, laag 2, meestal geen configuratie nodig |
| **Router** | Verbindt verschillende netwerken | Werkt op IP-adressen, laag 3, moet vaak ingesteld worden |
| **Access Point** | Maakt draadloos netwerk mogelijk | Verbindt laptops/tablets via Wi-Fi |
| **Server** | Levert diensten (web, mail, DHCP) | Kan automatisch IP-adressen uitdelen of websites/mail hosten |

## 4. Verbindingen (kabels)
- **Straight-through:** Verbindt ongelijk apparaat (PC ↔ Switch).  
- **Cross-over:** Verbindt gelijk apparaat (PC ↔ PC, Switch ↔ Switch).  
- **Serial:** Router ↔ Router verbinding.  
- **Kleur in PT:**  
  - Groen = verbinding werkt  
  - Rood = verbinding werkt nog niet (configuratie nodig)

## 5. IP-adressen & subnetten
- **IP-adres:** Uniek nummer voor een apparaat, zodat apparaten elkaar kunnen vinden.  
  - Formaat: 192.168.1.1 (vier groepen van 0–255)  
- **Subnet mask:** Bepaalt welk deel netwerk-ID is en welk deel host-ID.  
  - 255 = netwerk, 0 = apparaat (host)  
- **Adresklassen:**  
  - A: 1–127 (grote netwerken)  
  - B: 128–191 (middelgrote netwerken)  
  - C: 192–223 (kleine netwerken, LAN)  
- **Private IP-adressen:** Alleen lokaal bruikbaar (niet op internet):  
  - 10.x.x.x, 172.16.x.x–172.31.x.x, 192.168.x.x

## 6. Routing (verkeer tussen netwerken)
- Routers kennen standaard alleen direct verbonden netwerken.  
- Om verkeer naar andere netwerken te sturen → **Static routing**: handmatig vertellen naar welke router het pakket moet.  
- **Inspect tool:** Bekijk routing-tabel en controleer dat routers weten waar ze pakketten naartoe moeten sturen.

## 7. DHCP & Servers
- **DHCP-server:** Geeft automatisch IP-adressen aan apparaten.  
- **DNS-server:** Zet IP-adressen om in namen (bv. 192.168.1.1 → web).  
- **Webserver:** Levert websites via HTTP/HTTPS.  
- **Mailserver:** Beheert e-mailaccounts via POP3/SMTP.  
- **Randapparatuur:** Printer, tablet, TV → kan IP-adres krijgen en communiceren.

## 8. Wi-Fi
- Laptops/tablets hebben Wi-Fi-module nodig.  
- Access-point zendt **SSID** uit en maakt verbinding mogelijk.  
- Beveiliging:  
  - WEP/WPA → makkelijk te kraken  
  - WPA2 → veiliger  
- Onbeveiligd → apparaten verbinden automatisch.

## 9. Praktische tips
- Switches leren automatisch MAC-adressen → weinig configuratie nodig.  
- Full Duplex → beide kanten kunnen tegelijk data versturen, voorkomt botsingen.  
- VLAN → logische segmentatie van poorten.  
- Simulation mode = essentieel voor troubleshooting.  
- Router configuratie: IP + subnet verplicht; bij serial ook clock-rate instellen.  
- Static routing = eenvoudigste manier om routers andere netwerken te laten leren.

