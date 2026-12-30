# HomePanel

Een dashboard voor in huis, voor een tablet aan de muur, je telefoon of je pc. HomePanel laat zien wat er thuis gebeurt
(stroom, licht, muziek, verwarming, camera's, agenda) en bedient het ook. Het draait op je eigen server of
Raspberry Pi, in je eigen netwerk.

![Het overzicht overdag, met het huis, de energiestromen, agenda, meldingen en muziek](docs/afbeeldingen/dag.png)

| 's Avonds | Energie | Verlichting |
|---|---|---|
| ![Overzicht in het donker](docs/afbeeldingen/avond.png) | ![Grafiek van zon, accu en net](docs/afbeeldingen/energie.png) | ![Lampen per kamer](docs/afbeeldingen/verlichting.png) |

*De schermafbeeldingen komen uit de demo; alle gegevens zijn verzonnen.*

## Wat kan het?
- **Levende tekening van je huis:** stroom loopt zichtbaar van zon, accu en net naar huis en auto. De tekening volgt dag en nacht, het weer, de lampen en de wasmachine.
- **Energie:** verbruik, zonnestroom, thuisaccu, gas, water en energieprijzen per dag, week, maand en jaar.
- **Bediening:** lampen, stekkers, muziek, thermostaten, tv, stofzuigers en alarm.
- **Meldingen:** wasmachine klaar, er is aangebeld, de kat is binnen, het pakket komt eraan.
- **Automatisering:** scèneknoppen en regels, zoals "zet de boiler uit bij te veel verbruik".
- **Apple Woning:** apparaten doorgeven via de ingebouwde HomeKit-brug.
- **Naar eigen smaak:** onderdelen, volgorde, kleuren en achtergrond stel je in op de beheerpagina. Nederlands en Engels.

## Plugins
Elke plugin zet je los aan of uit.

| | |
|---|---|
| **Energie** | HomeWizard (P1-meter, kWh-meters, stekkers, watermeter), SolarEdge, Anker Solix, TP-Link Tapo |
| **Licht en klimaat** | Philips Hue, tado°, Adax |
| **Muziek en tv** | Sonos, WiiM, Philips TV, Apple TV |
| **Veiligheid** | ONVIF- en Hikvision-camera's, EZVIZ, Jablotron, X-Sense |
| **Huis en dieren** | Roborock, Bambu Lab, Sure Petcare, ZeroMOUSE |
| **Onderweg** | Skoda, Volkswagen, DHL, Picnic |
| **Overig** | Google Agenda, weer (Open-Meteo, Buienradar), NU.nl, Synology NAS, TP-Link Deco |

## Installeren
Op een Raspberry Pi 4 of 5 (64-bit), of een andere computer met Debian of Ubuntu:

```bash
curl -fsSL https://raw.githubusercontent.com/jsstelt/homepanel/main/pi/install.sh | sudo bash
```

Dit installeert Docker, bouwt de app en start hem. Daarna open je:
- het dashboard: `http://<ip-adres>:8080`
- de instellingen: `http://<ip-adres>:8080/admin`

Nieuwe versies installeer je met de knop **Bijwerken** bij Instellingen → Software.
Liever een kant-en-klare SD-kaart? Zie [docs/pi.md](docs/pi.md).

> **Let op:** HomePanel is bedoeld voor je eigen netwerk. Zet poort 8080 niet open naar internet. De instellingen hebben
> standaard geen wachtwoord; dat zet je aan op de beheerpagina. Wachtwoorden en sleutels blijven op je eigen server.

## Nieuw
- v2.39.0: een tweede print op dezelfde dag geeft weer een melding, net als een eigen melding uit Automatisering met dezelfde tekst.
- v2.38.0: zelf kiezen hoeveel cirkels er staan (3, 4 of 5) en wat elke cirkel toont; lange meldingen verschuiven het scherm niet meer; Jablotron logt weer goed opnieuw in.
- v2.37.0: nieuw adres op GitHub (jsstelt/homepanel) in de installatie en de updater.
- v2.36.0: de app heet nu HomePanel (browsertabblad, instellingen en de brug in Apple Woning).
- v2.35.0: een tweede was op dezelfde dag geeft weer een melding (ook bij droger, vaatwasser, stofzuigers, aanbellen en de kat).

Ouder: zie [CHANGELOG.md](CHANGELOG.md).

## Voor ontwikkelaars
<details>
<summary>Indeling, uitrollen en versies uitbrengen</summary>

```
app/                  de app (Dockerfile, Python-code en in static/ de pagina's)
config/www/paneel/    tekeningen van het huis (SVG)
pi/                   installatie en updates op een Pi of server
demo/                 demo met verzonnen gegevens (demo/bouw.ps1)
tools/                hulpscripts, zoals release.sh
```

- De technische naam is nog `wandpaneel` (container en map `/opt/wandpaneel`).
- Testversie uitrollen naar je eigen server: `bash app/deploy.sh`.
- Versie uitbrengen: zet bij **Nieuw** een regel `- vX.Y.Z: …` (die tekst staat in de updatemelding), commit, en draai
  `bash tools/release.sh X.Y.Z`. Laat ongeveer vijf regels staan en verplaats oudere naar `CHANGELOG.md`.
- Verander je een bestand in `static/`, hoog dan ook `?v=` op in `index.html` en `admin.html`.
</details>
