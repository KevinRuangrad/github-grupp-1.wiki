# Astronomy Picture of the Day (APOD)  

NASA Explorer inkluderar en funktion där användaren kan se **NASA:s dagliga astronomibild**, känd som **Astronomy Picture of the Day (APOD)**. Varje dag hämtas en ny bild tillsammans med en beskrivning från NASA:s öppna API.  

---

## **Funktioner**  
- **Dagens astronomibild** – Visar en ny rymdbild varje dag.  
- **Beskrivning från NASA** – Information om bilden och dess betydelse.  
- **Välj datum** – Användaren kan välja ett tidigare datum för att se äldre APOD-bilder.  

---

## **Dark/Light Mode Funktionalitet**
Alla sidor innehåller en knapp som låter användaren växla mellan mörkt och ljust tema. Knappen sparar valet i localStorage, så att temat bevaras vid omladdning av sidan.

- **Dark mode** – Standardläge med en mörk bakgrund och ljus text.
- **Light mode** – Ljusschema med vit bakgrund och mörk text.

---

## **Viktiga filer**  
- **`subpages/apod.html`** – HTML-sidan som visar Astronomy Picture of the Day.  
- **`css/style.css`** – Stilmallar för APOD-sektionen.  
- **`main.js`** – Hämtar och visar APOD-data från NASA:s API.  

---

## **API som används**  
APOD-funktionen hämtar data från **NASA:s APOD API**:  
 [NASA APOD API](https://api.nasa.gov/)  

---

## **Arbetsgång**
- **HTML** - Ansvarig Kevin med support av Linn
- **CSS** - Ansvarig Kevin med support av Linn
- **JS** - Ansvarig Kevin med support av Linn och Younes
- **Dark/light mode** - Younes med support av Kevin och Linn

---

## **Vidareutveckling & Möjliga förbättringar**
Möjliga framtida uppdateringar:

* Favoritmarkera bilder för att spara APOD-bilder i en lista.
* Sökfunktion för att filtrera bilder efter ämne.
* Video-support – APOD kan ibland vara en video, och vi kan förbättra stödet för detta.
