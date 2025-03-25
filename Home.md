# **Introduktion**

**NASA Explorer** är en interaktiv webbapplikation som gör det möjligt att utforska rymden genom realtidsdata från NASA:s öppna API:er. Genom att hämta bilder och information direkt från NASA kan användare ta del av spektakulära astronomibilder och fotografier från Mars-rovermissionerna.

Genom att använda NASA:s API kan vi erbjuda:
* Dagens astronomibild från NASA:s "Astronomy Picture of the Day" (APOD).
* Foton från Mars-rovermissioner, inklusive bilder tagna av Curiosity och Perseverance.
* Interaktivitet och ett mörkt tema, vilket förbättrar användarupplevelsen.

Denna Wiki är författad av Ida Lindkvist

---

## Syfte
Projektet skapades som en del i kursen Versionshantering på Grit Academy. 
Vår ide var att skapa en lättillgänglig och visuellt engagerande upplevelse av rymdforskning.

---

### Gruppen
Gupp 1 består utav:
| Utvecklare            | Ansvarsområde |
|----------------------|----------------------------------|
| **Kevin Ruangrad**  | Project lead, frontend development & API integration |
| **Linn Ahlrot Sahlén** | Frontend development, API integration & navigation|
| **Ida Lindkvist**   | Frontend development, CSS styling & Wiki |
| **Younes Rahomoussa** | Frontend development, JavaScript |

---

### Planering och Kommunikation
Vi har främst kommunicerat via Discord.
För att säkerställa att alla krav uppfylls samt för att veta vem som har gjort vad har vi använt oss utav Github Projects.
Länk till vårt projekt hittar du här: [Github Projects Grupp 1](https://github.com/users/KevinRuangrad/projects/3)

---

### Grafisk Profil och Mockups
![Skiss över hemsidan](https://github.com/KevinRuangrad/github-grupp-1/blob/main/images/skiss.jpg)
![Mockup](https://github.com/KevinRuangrad/github-grupp-1/blob/main/images/Mockup.jpg)
![Wireframe](https://github.com/KevinRuangrad/github-grupp-1/blob/main/images/Wireframe.jpg)

---

## Tekniker & API:er
NASA Explorer är byggd med HTML, CSS och JavaScript.
De huvudsakliga API:erna som används:

* [NASA APOD API](https://api.nasa.gov/) – Hämtar dagens astronomibild och information.
* [NASA Mars Rover Photos API](https://api.nasa.gov/) – Hämtar bilder tagna av Mars-roverna.

Webbapplikationen är responsiv och innehåller en dark mode-funktion, samt en dynamisk navigation för enkel åtkomst till alla sidor.

---

# **Projektstruktur**
Denna sektion ger en översikt av hur NASA Explorer är organiserat, inklusive mappstruktur och viktiga filer.

## Övergripande struktur
**NASA-Explorer**
* CSS - Stilmallar (CSS-filer)
* images - Bilder och ikoner
* js - JavaScript-filer
* subpages - Undersidor (APOD, Mars, About)
* index.html - Startsidan
* main.js - Huvudscript för API-anrop och funktionalitet
* README.md - Dokumentation
* Wiki - Dokumentation

## Viktiga filer och mappar 
- **`index.html`** – Startsidan med navigation och välkomsttext.  
- **`subpages/apod.html`** – Sida för Astronomy Picture of the Day (APOD).  
- **`subpages/mars.html`** – Sida för Mars Rover Photos, inklusive bildval baserat på kamera. 
- **`subpages/about.html`** – Information om projektet och teamet. 
- **`css/style.css`** – Huvudstil för hela webbplatsen, inklusive layout, färger och dark mode. 
- **`main.js`** – Hämtar data från NASA:s API:er (APOD och Mars Rover). Hanterar navigation och interaktivitet. Implementerar dark mode och andra UI-funktioner.


